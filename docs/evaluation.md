# Evaluation plan

Goal: show that AirBind stops the AirSnitch attacks on one OpenWrt router,
and measure what it costs.

## Setup

- **Router:** the target OpenWrt device, with two SSIDs on the same radio:
  - `AirBind-Lab` (this project), and
  - `Guest-Open` (an open network, as in the paper's guest scenario), plus
    a stock WPA2-PSK network with client isolation on as the baseline.
- **Victim:** a phone or laptop with a fixed MAC, recorded in the table.
- **Attacker:** a Linux laptop with an injection-capable USB adapter, running
  the AirSnitch authors' open-source test suite (see the paper's artifact).
- Only devices you own. Record versions as in verification.md.

## 1. Security: AirSnitch before and after

Run every test in the suite in three configurations:

| Configuration | Expected |
| --- | --- |
| Baseline: stock WPA2-PSK with client isolation | Some attacks succeed (reproduces the paper) |
| AirBind, attacker is a legitimate user (own row in the table) | 0 attacks succeed |
| AirBind, attacker on `Guest-Open` using the victim's MAC | 0 attacks succeed; `airbind-monitor` logs the kick |

Record each technique separately: group-key injection, broadcast reflection,
gateway bouncing, port stealing (same SSID, other SSID), and the chained
two-way MitM. A result counts as stopped only if the victim receives no
injected packet and the attacker captures no victim traffic.

## 2. Overhead

- Throughput: `iperf3` between the victim and a wired host, upload and
  download, 5 runs × 30 s each, baseline vs AirBind.
- Latency: `ping` 1000 packets, median and 99th percentile.
- Multicast cost: stream an mDNS-heavy or multicast workload to 1, 5, and 10
  clients; compare airtime with and without `multicast_to_unicast`.
- Router CPU: `top` during the iperf3 runs.

## 3. False alarms and usability

- Roam the victim between 2.4 and 5 GHz and back, 20 times; count monitor
  kicks (target 0).
- Sleep and wake the victim 20 times; count failed reconnects.
- Reboot the router; check that every user reconnects and gets the same IP.

## Reporting

For each run, keep: configuration, test name, success/failure, pcap path,
and the `logread -e airbind` excerpt. Summarize as attacks stopped out of
attacks attempted, plus overhead and false-alarm counts.
