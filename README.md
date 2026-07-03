# Net Guard 🛡️

**Net Guard** is a cross-platform, terminal-based DoS/DDoS detection and auto-blocking tool written in Python. It sniffs live traffic with **Scapy**, detects abusive IPs using both burst and sustained rate analysis, automatically blocks them at the OS firewall level, and displays everything on a live **Rich** dashboard.

<img width="1365" height="767" alt="Screenshot 2026-07-01 131554" src="https://github.com/user-attachments/assets/ce89925f-2f51-4fa0-baa6-1122b222e1a1" />

<img width="1361" height="508" alt="Screenshot 2026-07-01 131644" src="https://github.com/user-attachments/assets/7c3b2625-75f3-4094-9759-71d0a36edd40" />


```
┌────────────────────────────────────────────┐
│              Net Guard — Status             │
│  Uptime: 00:04:12   OS: Linux               │
│  Profile: Small Office / SMB                │
│  Packets seen: 128,402   Blocked IPs: 2     │
└────────────────────────────────────────────┘
┌──── Blocked IPs ────┐  ┌──── Top Talkers ────┐
│ IP        Reason ..│  │ IP        Pkts  ..  │
└──────────────────────┘  └──────────────────────┘
┌──────────────── Event Log ─────────────────┐
│ [12:04:03] Blocking 10.0.0.55 [BURST] ...  │
└──────────────────────────────────────────────┘
```

## Features

- **Network profile selector** — pick Home, Small Office, School/University, Enterprise, Data Centre/ISP, or enter fully custom thresholds at launch. Each profile ships with tuned `threshold_pps` / `burst_threshold` values and a short rationale explaining the numbers.
- **Cross-platform firewall integration** — blocks/unblocks IPs using `netsh advfirewall` on Windows and `iptables` on Linux.
- **Dual detection engine**:
  - **Burst detection** — flags an IP that sends an abnormal number of packets within a very short rolling window (e.g. 300 packets in 0.2s).
  - **Sustained rate detection** — flags an IP whose average packets/sec over the evaluation interval exceeds the configured threshold.
- **Whitelist support** — trusted IPs (e.g. `127.0.0.1`, your gateway) are never blocked.
- **Persistent logging** — blocked IPs are saved to a JSON log on exit, with the option to re-block them automatically on the next run.
- **Live terminal dashboard** (via `rich`) showing uptime, OS, active profile, packet counters, blocked IPs, top talkers, and a rolling event log. Falls back to plain console output if `rich` isn't installed.
- **Graceful shutdown** — `Ctrl+C` triggers cleanup: all firewall rules added by Net Guard are removed and the blocked-IP log is saved (`atexit` + signal handling).
- **Config file support** — a `net_guard_config.json` is created on first run and can be edited to change defaults (whitelist, log file name, dashboard refresh rate, etc.).

## Requirements

- Python 3.8+
- [Npcap](https://npcap.com/) (Windows only, required by Scapy for packet capture)
- Root / Administrator privileges (required to sniff packets and modify firewall rules)

```bash
pip install scapy rich
```

## Installation

```bash
git clone https://github.com/<your-username>/net-guard.git
cd net-guard
pip install -r requirements.txt   # or: pip install scapy rich
```

## Usage

**Linux / macOS:**
```bash
sudo python3 net_guard.py
```

**Windows** (run terminal as Administrator):
```powershell
python net_guard.py
```

On launch you'll be prompted to select a network profile:

```
[1] Home / Personal
[2] Small Office / SMB
[3] School / University
[4] Enterprise / Corporate
[5] Data Centre / ISP Edge
[6] Custom
```

Choosing 1–5 auto-applies tuned thresholds; choosing 6 lets you enter your own `threshold_pps`, `burst_threshold`, `burst_window`, and `eval_interval` values.

Press **Ctrl+C** at any time to stop monitoring. Net Guard will remove all firewall rules it created and save a log of blocked IPs to `net_guard_blocked.json`.

## Configuration

On first run, Net Guard creates `net_guard_config.json` with these defaults:

| Key | Default | Description |
|---|---|---|
| `threshold_pps` | `150` | Sustained packets/sec from one IP that triggers a block |
| `burst_threshold` | `300` | Packets from one IP within `burst_window` seconds that triggers a block |
| `burst_window` | `0.2` | Seconds used to measure a burst |
| `eval_interval` | `1.0` | How often (seconds) sustained rates are evaluated |
| `whitelist` | `["127.0.0.1", "::1"]` | IPs that will never be blocked |
| `log_file` | `"net_guard_blocked.json"` | Where blocked-IP history is saved |
| `dashboard_refresh` | `0.5` | Seconds between dashboard redraws |

Values chosen via the network profile selector at launch override the config file for that session.

## How It Works

1. **Privilege check** — exits early if not run as root/Administrator.
2. **Config + profile load** — merges `net_guard_config.json` with the profile you select.
3. **Packet capture** — Scapy sniffs all IP traffic; every packet updates per-IP counters.
4. **Detection**:
   - A rolling timestamp window per IP checks for burst floods.
   - Every `eval_interval` seconds, per-IP packet counts are checked against the sustained threshold.
5. **Blocking** — on trigger, the IP is blocked via `iptables` (Linux) or `netsh advfirewall` (Windows) and recorded in memory.
6. **Dashboard** — a `rich.Live` view refreshes on a timer, showing stats, blocked IPs, top talkers, and the event log.
7. **Cleanup** — on exit (including Ctrl+C), all rules created by Net Guard are removed and the blocked-IP list is persisted to disk for optional re-blocking next run.

## Disclaimer

Net Guard modifies your system firewall rules automatically. Use it only on networks and systems you own or have explicit permission to monitor and defend. Test thresholds carefully (start with the Custom profile on a non-critical network) before relying on it in production — overly aggressive thresholds can block legitimate traffic.


