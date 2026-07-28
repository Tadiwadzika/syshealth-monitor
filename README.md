# 🩺 syshealth-monitor

A lightweight Bash-based Linux system health monitor. Zero third-party dependencies — built entirely on native Linux CLI tools (`df`, `free`, `uptime`, `ps`, `systemctl`, `who`).

## Features

- **Disk usage** — monitors root partition capacity with WARN (>80%) / CRITICAL (>90%) thresholds
- **Memory usage** — tracks used vs total RAM with the same threshold model
- **CPU load** — normalizes load average against core count (`nproc`) for accurate multi-core reporting
- **Active sessions** — reports logged-in users via `who`
- **Service status** — checks whether key services (e.g. `ssh`, `cron`) are running via `systemctl`
- **Top processes** — lists the top 5 processes by CPU and by memory usage
- **Structured logging** — appends ISO-8601 timestamped, leveled log entries to `~/.local/state/syshealth/health.log`
- **Terminal-aware color output** — color-coded (green/yellow/red) when run interactively, plain text when run via cron or piped to a file
- **Cron-ready** — designed to run silently on a schedule with no visual glitches in logs

## Usage

Clone and run directly:

```bash
git clone https://github.com/<your-username>/syshealth-monitor.git
cd syshealth-monitor
chmod +x syshealth.sh
./syshealth.sh
```

## Automating with cron

To run automatically every 15 minutes:

```bash
crontab -e
```

Add:
