# AirBind design

## Threat model

Taken from AirSnitch: the attacker is **already on the network**, either on
an open guest SSID or with their own valid credentials. Nothing is cracked
from outside. The attacker wants to **inject** packets to a victim, to
**intercept** the victim's traffic, or both, which together give a two-way
machine-in-the-middle.

Out of scope: attackers without any network access, RF jamming, and
compromise of the router itself.

## Root cause

Client isolation has to hold at three layers, and each layer trusts an
address the client chose:

| Layer | What the AP trusts | AirSnitch technique |
| --- | --- | --- |
| A, encryption | the shared group key | group-key injection, broadcast reflection |
| C, switching | MAC → port, learned from traffic | port stealing |
| B, routing | IP → MAC, learned from traffic | gateway bouncing |

The login is never consulted. AirBind makes the login the only source of
identity: keys, MAC, port, and IP are bound when the client connects, and are
never learned from traffic.

## Prototype architecture

```
                 bindings.conf  (the binding table: user, vid, mac, passphrase)
                        |
                  airbind-gen
          +-------------+--------------+------------------+
          v             v              v                  v
   wireless (hostapd)  network      dhcp (dnsmasq)    firewall (fw4/nftables)
   wifi-station:       one /30      static lease      zone 'airbind': forward REJECT
     PSK bound to MAC  interface    per user          set: (IP . MAC) pairs
   wifi-vlan:          per user                       strict reverse-path check
     one VLAN per user
          |
   airbind-monitor (hostapd_cli -a) --> deauth + syslog on MAC takeover
```

The full design in the presentation has a control-plane authenticator that
writes the table at login, and a controller that replicates it across APs.
The prototype replaces both with a static file on one router. That is enough
to test whether the bindings stop the attacks. Making the table dynamic is a
separate step (see "Next steps").

## Attack-by-attack coverage

### Group-key injection (Technique 1, layer A)

*Attack:* every client on a network holds the same group key (GTK). The
insider wraps a unicast packet in a group frame, spoofs the AP as sender, and
transmits it straight to the victim. The AP never sees the frame.

*AirBind:* each user is on their own VLAN, and hostapd keeps a separate group
key per VLAN. The attacker's GTK is not the victim's GTK, so the forged
frame fails decryption at the victim. `multicast_to_unicast` additionally
delivers group traffic as per-client unicast copies, so nothing legitimate
depends on the shared key.

*Verify:* the per-VLAN GTK behavior on your hostapd build (verification.md, V3).

### Broadcast reflection (layer A)

*Attack:* the insider sends a fake broadcast carrying a unicast payload; the
AP re-encrypts it with the victim network's group key.

*AirBind:* the reflected frame stays inside the attacker's own VLAN and is
encrypted with the attacker's own group key. No other user is on that VLAN.

### Port stealing (layer C)

*Attack:* the insider reconnects, often on a different SSID, using the
victim's MAC. The AP's switch learns that MAC on the attacker's port and
sends the victim's downlink traffic there.

*AirBind:*
1. On the AirBind SSID, the victim's passphrase only works for the victim's
   MAC, and the attacker's passphrase only works for the attacker's MAC.
   Connecting with the victim's MAC requires the victim's passphrase.
2. On another SSID (for example an open guest network), the attacker can use
   any MAC, but that SSID is a separate layer-2 segment. The victim's traffic
   is routed out of the victim's own VLAN interface, which is never bridged
   with the guest network, so there is no shared switch for the stolen MAC to
   poison.
3. `airbind-monitor` treats a bound MAC appearing on any other monitored
   interface as an attack: it deauthenticates the newcomer and logs it.
4. Required PMF (`ieee80211w=2`) means hostapd runs an SA Query before
   replacing an existing association for the same MAC on the same BSS.

### Gateway bouncing (layer B)

*Attack:* the insider sends a packet addressed to the victim's IP but the
gateway's MAC. Layer-2 isolation lets it through, and the router routes it
back down to the victim.

*AirBind:* the `airbind` firewall zone has `forward REJECT`, and each user is
a separate interface, so routing from one user's interface to another's is
rejected. Only `airbind → wan` forwarding is allowed.

### IP/MAC spoofing in general

In the `airbind` zone's input and forward chains, before any other rule:

1. DHCP requests are accepted only from bound MACs.
2. IPv6 is dropped (the prototype is IPv4-only; see limitations).
3. A strict reverse-path check (`fib saddr . iif oif missing drop`) drops a
   packet whose source IP does not route back out of the interface it arrived
   on. Alice's interface can only carry Alice's subnet.
4. Any (source IP, source MAC) pair that is not in the binding set is
   dropped.

Together with the per-MAC passphrase, this gives the full chain:
passphrase → MAC → VLAN interface → IP.

## Limitations of the prototype

- **Static table.** Bindings come from a file, not from a login. Adding a
  user means editing the file and re-running the generator.
- **One router.** No controller and no cross-AP replication.
- **Scale.** One VLAN and one `/30` per user suits a lab of tens of users, not
  a campus. The address plan caps at 254 users (`vid` 1–254).
- **IPv4 only.** IPv6 is dropped on AirBind networks rather than bound.
- **ARP is not filtered.** The nftables `inet` chains do not see ARP. This
  matters little here because each user's segment holds a single client, but
  a full design would bind ARP too.
- **Stable MACs required.** Per-connection MAC rotation breaks the
  passphrase-to-MAC binding.
- **The monitor is reactive.** It kicks a takeover attempt after the
  association completes. The per-MAC PSK and separate VLANs are what actually
  prevent the attack; the monitor adds detection and cleanup.
- **WPA2-PSK + PMF, not WPA3-SAE.** Per-station passphrases are simplest with
  WPA2-PSK. With one passphrase per user, the WPA2-Personal weakness where any
  insider can decrypt others no longer applies. WPA3-SAE with per-user
  `sae_password` entries is a later step.

## Next steps

1. **Dynamic binding.** Replace PSKs with 802.1X (WPA2/3-Enterprise and
   FreeRADIUS), returning the VLAN per user from RADIUS. The login identity
   then writes the binding.
2. **Bind on first lease.** Populate the (IP, MAC) set from dnsmasq lease
   events instead of static leases.
3. **Multi-AP.** Replicate the table to several APs and the gateway, keeping
   enforcement decisions local to each AP.
4. **WPA3-SAE** with per-user passwords and VLANs.
