# Endpoint mode: AirBind without changing the network

> **⚠️ Untested.** Only the read-only `check` command has been run. See the
> status note in the [README](../README.md).

The router prototype needs control of the access point. Endpoint mode is for
the other case: networks you do not own (campus guest Wi-Fi, hotels), or
networks whose hardware cannot run OpenWrt or should not be changed.

It cannot restore client isolation. An insider can still deliver packets to
you and intercept your frames. What it does is make both of those useless,
by moving AirBind's bindings from the access point into cryptography on the
device.

## The same principles, keyed instead of addressed

A WireGuard-style overlay already has AirBind's properties:

| AirBind principle | Endpoint equivalent |
| --- | --- |
| One identity per client, bound at login | One keypair per device (WireGuard key or mTLS certificate). Identity is the key, never the MAC or IP |
| Identify the sender by key, not by MAC | Every packet is authenticated against the peer's key; anything else is dropped, whatever addresses it claims |
| No shared group keys | Per-peer session keys; there is no group key to abuse |
| Moving needs proof | A peer's endpoint address changes only after an authenticated packet arrives from the new address |

## What each attack gets the attacker

| Attack | Unprotected endpoint | Endpoint mode |
| --- | --- | --- |
| Port stealing (interception) | Plaintext traffic and DNS | Tunnel ciphertext only |
| Group-key injection | Forged packets delivered | Dropped by the kernel (unicast-in-L2-multicast) and by the inbound filter |
| Gateway bouncing | Reaches the victim's open ports | Inbound filter drops unsolicited LAN traffic |
| Two-way machine-in-the-middle | Full control of plaintext sessions | Can still **drop or delay** traffic, and sees packet sizes and timing |

Availability and metadata are the residual risks. Only a network-side defense
such as the router prototype addresses those.

## The four layers

### 1. Full tunnel, DNS included

Send all traffic through an encrypted tunnel that ends outside the local
network: WireGuard to a server you control, or Tailscale with an exit node.
DNS must go through the tunnel too, or an interceptor still sees every name
you look up.

Check: `ip route get 1.1.1.1` should name the tunnel interface, not the
Wi-Fi interface.

### 2. Kernel drops for forged group frames

Linux can drop unicast IP packets that arrive inside a link-layer broadcast or
multicast frame. That is exactly the shape of AirSnitch's group-key injection
(and of the older Hole196 attack these settings were added for):

```
net.ipv4.conf.all.drop_unicast_in_l2_multicast = 1
net.ipv6.conf.all.drop_unicast_in_l2_multicast = 1
net.ipv4.conf.all.drop_gratuitous_arp = 1
```

These protect even without a tunnel. Check that your kernel applies the
`all` value to the Wi-Fi interface; if not, also set the per-interface key
(`net.ipv4.conf.<if>.…`).

### 3. Inbound filter on the LAN interface

Drop every new inbound connection that arrives directly from the Wi-Fi
interface. Replies to your own connections, DHCP offers, and IPv6 neighbor
discovery still pass, and traffic arriving through the tunnel is untouched.
This removes the target for gateway bouncing and any other injection that
gets past layer 2.

### 4. Detection

Alert when the gateway's MAC address changes during a session, a common
symptom of the interception step. This is each device's own version of
`airbind-monitor`.

## Using the script

```sh
scripts/airbind-endpoint check         # read-only report on all four layers
sudo scripts/airbind-endpoint apply    # layers 2 and 3 (runtime only)
scripts/airbind-endpoint watch         # layer 4, in a terminal or as a user service
sudo scripts/airbind-endpoint remove   # remove the inbound filter
```

The script does not start a tunnel (layer 1); use your VPN client and confirm
the result with `check`. It installs its filter as its own nftables table,
`inet airbind_endpoint`, so it does not edit an existing firewalld, ufw, or
nftables configuration. A drop in any table is final, so the filter applies
even alongside those tools.

The LAN interface is detected from the main routing table's default route.
Override it with `AIRBIND_LAN_IF=wlan0`.

### Making it persistent

`apply` changes runtime state only. To keep it across reboots:

- Kernel drops: put the three settings above in `/etc/sysctl.d/90-airbind.conf`.
- Inbound filter: run `airbind-endpoint apply` from a NetworkManager
  dispatcher script (`/etc/NetworkManager/dispatcher.d/`) on `up` for the
  Wi-Fi interface, so the interface name is always current.

## Limitations

- **Unmanaged devices are not covered.** Printers, IoT devices, and TVs that
  cannot run an agent stay exposed. On networks you control, they are the
  case for the router prototype.
- **Local discovery breaks.** mDNS, AirPlay, Chromecast, and printer
  discovery are plaintext LAN protocols, and the inbound filter blocks them.
  Remove the filter on trusted networks.
- **Opt-in per device.** A network owner cannot enforce endpoint mode on
  guests.
- **Captive portals** require reaching the local network before the tunnel
  comes up; that window is unprotected.
- **Denial of service and metadata** remain, as above.
- **Linux only** for now. macOS and Windows offer equivalents (VPN plus the
  built-in firewall blocking all inbound connections), but no script is
  provided.

## Relation to the router prototype

The two are complementary, defense in depth:

| | Router prototype | Endpoint mode |
| --- | --- | --- |
| Needs | Control of the AP (OpenWrt) | Control of the device |
| Protects | Every client, including unmanaged ones | Only devices running it |
| Stops interception | Yes | Makes it useless (ciphertext only) |
| Stops denial of service | Removes the MitM position (RF jamming still possible) | No |
| Works on others' networks | No | Yes |
