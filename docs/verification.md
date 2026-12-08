# Verification checklist

The prototype relies on behavior of OpenWrt, hostapd, and the radio driver
that has not yet been checked on real hardware. Check each item on the target
router before running the evaluation. Record the OpenWrt version, `wpad`
package version, router model, and driver next to each result.

| ID | Assumption | How to check | If it fails |
| --- | --- | --- | --- |
| V1 | `wifi-station` entries become hostapd per-station PSKs, and a PSK with a `mac` only authenticates that MAC | Inspect the generated hostapd config and PSK file under `/var/run/` (`ls /var/run/hostapd-*`). Try alice's passphrase from bob's MAC: it must fail | Without the MAC restriction the passphrase-to-MAC binding is gone; per-user VLANs still hold, but port stealing on the AirBind SSID becomes possible |
| V2 | `wifi-vlan` + `dynamic_vlan=2` creates one VLAN netdev per user, attaches it to the user's `ab_<user>` network, and rejects stations with no VLAN | `ip link`, `ifstatus ab_alice`, `logread -e hostapd` while connecting; connect with the base passphrase: it must be rejected | Adjust the generated UCI options to whatever your OpenWrt version expects (check `/lib/netifd/hostapd.sh`) |
| V3 | hostapd uses a different group key (GTK) for each VLAN | Connect two Linux clients with `wpa_supplicant -dd -K` (prints keys; lab use only) and compare the GTKs | Group-key injection is not stopped; enable per-station random GTKs if your build supports them, and record this as an open gap |
| V4 | `multicast_to_unicast` is accepted on the wifi-iface | `logread` shows no warning; `hostapd_cli -i <bss> get_config` or the generated config contains it | Remove the option; group-key protection then rests on V3 alone |
| V5 | `ieee80211w=2` triggers an SA Query before an existing association for the same MAC is replaced | `logread -e hostapd` while reassociating a second device with a cloned MAC | Port stealing on the same BSS relies on V1 alone |
| V6 | fw4 includes `/usr/share/nftables.d/table-pre/*.nft` at table level and `chain-pre/<chain>/*.nft` at the start of that chain | After install: `nft list chain inet fw4 input_airbind` shows the AirBind rules first; `nft list set inet fw4 airbind_bind` shows the pairs | Move the rules into a UCI `include` section with the matching `position` |
| V7 | `ether saddr` matches in the `input` and `forward` hooks for packets from the VLAN interfaces | Send traffic from a client with a spoofed IP; the `airbind_bind` drop counter rises (add `counter` while testing) | Move the MAC check to a `bridge` family table or to the `prerouting` hook |
| V8 | hostapd_cli on this build emits `AP-STA-CONNECTED <mac>` to action scripts, and `hostapd_cli sta <mac>` lists associated stations | Run `hostapd_cli -i <bss> -a /bin/echo` and connect a client | Parse `ubus subscribe hostapd.<bss>` events instead |
| V9 | Each user's DHCP lease is the static `.2` address | Connect alice; `cat /tmp/dhcp.leases` | Fix the `dhcp.ab_*` sections; the IP binding depends on it |

Lab safety: test only on networks and devices you own or are authorized to
test, as the AirSnitch authors did.
