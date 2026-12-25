# Incident Report — Day 4 (SSH Probes & payment-api Outage)

- **Host / OS:** AWSPractionerr / Ubuntu 26.04.1 LTS
- **Severity:** SEV-2 (API unavailable) + Security Alert (unauthorized SSH probes)

## 1. SSH Probe Findings
- **Observed source IP & count:** `3 127.0.0.1`
- **Raw log evidence:** `Dec 23 16:17:40 AWSPractionerr sshd-session[3230]: Invalid user attacker_bot1 from 127.0.0.1 port 35480`
- **Unit(s) checked:** `ssh.service` / `ssh.socket`

## 2. payment-api Outage Timeline & Root Causes
- **Fault 1:** `payment-api.service: Failed to load environment files: No such file or directory` — Created missing `/etc/payment-api/config.env` with `APP_ENV=production` and `PORT=8080`, then ran `systemctl reset-failed payment-api` and restarted.
- **Fault 2:** `OSError: [Errno 98] Address already in use` — Identified conflicting `python3` process via `sudo ss -tlnp | grep 8080` (**PID 4085**), terminated it with `kill 4085`, cleared retry lockout with `sudo systemctl reset-failed payment-api`, and started the service.
- **Verification:** `systemctl is-active payment-api` returned `active`, and `curl -I http://127.0.0.1:8080` returned `HTTP/1.0 200 OK` (confirmed in JSON log: `MESSAGE: "127.0.0.1 - - [25/Dec/2026 10:37:52] \"HEAD / HTTP/1.1\" 200 -"`).

## 3. Disk & Prevention Action Items
- **Current journal disk usage:** `120.2M` (no drop-in cap configured in `/etc/systemd/journald.conf.d/`)
- **3 concrete fixes for production:**
  1. Add a `journald` drop-in config (`/etc/systemd/journald.conf.d/limits.conf`) with `SystemMaxUse=500M` to prevent runaway logs from filling the root volume.
  2. Enforce key-only SSH (`PasswordAuthentication no`), restrict port 22 via Security Group/firewall rules, and install Fail2ban to automatically block repeated failed auth probes.
  3. Add automated port/health-check monitoring and structured JSON log forwarding (e.g., CloudWatch Agent / Fluent Bit) to catch service crashes before customers report them.
