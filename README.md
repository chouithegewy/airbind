# AirBind on OpenWrt

AirBind is a defense against the Wi-Fi client-isolation attacks in
**AirSnitch** (Zhou et al., *Demystifying and Breaking Client Isolation in
Wi-Fi Networks*, NDSS 2026, doi:10.14722/ndss.2026.241282).

AirSnitch works because an access point trusts whatever MAC and IP address a
client claims. Nothing ties those addresses to the client's login. AirBind
binds one identity to every client and checks it at each layer: encryption,
switching, and routing.

This repository is the **bare-minimum prototype**: a single OpenWrt router, a
static binding table, and stock OpenWrt components (hostapd, netifd, dnsmasq,
fw4/nftables). The only new code is a config generator and a small monitor
script.

> **⚠️ Untested. Do not rely on this for real security.**
>
> Nothing here has been run against the AirSnitch attacks or deployed on a
> real router. The router scripts have only been syntax-checked, and the
> generator has been run against the example table. The endpoint script's
> read-only `check` has been run; `apply`, `remove`, and `watch` have not.
> The security claims depend on hardware, driver, and OpenWrt-version
> behavior listed in [docs/verification.md](docs/verification.md). Work
> through that checklist, and the plan in
> [docs/evaluation.md](docs/evaluation.md), before trusting any result.

## How it works, in one table

Each user gets one row in `bindings.conf`:

```
# user   vid   mac                 passphrase
alice    101   aa:bb:cc:00:01:01   alice-long-random-passphrase
```

From that row the generator derives everything else:

| Layer | Binding | Mechanism |
| --- | --- | --- |
| Encryption (A) | passphrase ↔ MAC | Per-station PSK (`wifi-station`) restricted to the user's MAC; another MAC cannot authenticate with it |
| Encryption (A) | user ↔ group key | Per-user VLAN; hostapd keeps a separate group key per VLAN |
| Switching (C) | user ↔ network port | Per-user VLAN interface (`wifi-vlan`); no shared bridge between users |
| Routing (B) | port ↔ IP | Per-user `/30` subnet `10.77.<vid>.0/30` plus a strict reverse-path check |
| Routing (B) | IP ↔ MAC | Static DHCP lease plus an nftables set that drops any other (IP, MAC) pair |
| Routing (B) | user ↔ user | Firewall zone with `forward REJECT`: no client-to-client routing, so no gateway bouncing |
| Moving needs proof | MAC ↔ session | Required PMF (802.11w SA Query) on reassociation, plus `airbind-monitor`, which kicks and logs a bound MAC that appears on the wrong network |

See [docs/design.md](docs/design.md) for how each AirSnitch technique is
stopped and what is deliberately left out.

No control of the access point? [docs/endpoint-mode.md](docs/endpoint-mode.md)
applies the same principles on the client instead, using a tunnel, kernel
drops, and an inbound filter, for networks you cannot or do not want to change.

## Requirements

- An OpenWrt router (23.05 or newer recommended) with a well-supported radio,
  for example an mt76-based device.
- The full `wpad` (for example `wpad-mbedtls`) instead of `wpad-basic-*`. The
  basic package lacks dynamic VLAN support.
- `hostapd-utils` for `hostapd_cli`, used by the monitor.
- For evaluation: a victim client and an attacker laptop with an
  injection-capable USB Wi-Fi adapter. See [docs/evaluation.md](docs/evaluation.md).

## Quick start

On the router:

```sh
opkg update
opkg remove wpad-basic-mbedtls          # or whichever wpad-basic-* is installed
opkg install wpad-mbedtls hostapd-utils

# Copy this repository to the router, then:
cp bindings.conf.example bindings.conf   # edit: real MACs, long random passphrases
vi airbind.env                           # radio, SSID, interface names

sh scripts/airbind-gen bindings.conf     # writes out/uci-batch and out/*.nft
sh scripts/airbind-install               # applies them and restarts services
```

`airbind-gen` only writes files into `out/`. Read them before running
`airbind-install`, which changes the router's configuration.

## Repository layout

```
airbind.env                     settings: radio, SSID, address plan, monitored interfaces
bindings.conf.example           the binding table (copy to bindings.conf; it holds secrets)
scripts/airbind-gen             binding table -> UCI batch + nftables fragments
scripts/airbind-install         applies the generated config on the router
scripts/airbind-monitor         hostapd_cli action script: detects MAC takeover attempts
scripts/airbind-endpoint        endpoint mode for Linux clients (check/apply/remove/watch)
files/etc/init.d/airbind-monitor  procd service that runs the monitor
docs/design.md                  threat model, attack-by-attack coverage, limitations
docs/verification.md            assumptions to check on real hardware
docs/evaluation.md              test plan: AirSnitch before/after, overhead, false alarms
docs/endpoint-mode.md           AirBind on the client, for networks you cannot change
```

## Client requirement

Because each passphrase is tied to one MAC, clients must keep a stable MAC
for this network. Android and iOS use a stable per-network randomized MAC by
default, which works: record that MAC in the table. Turn off any
"rotate MAC on every connection" option for the SSID.
