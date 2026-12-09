# 06 — Persistence

**MITRE:** [T1053.003 — Scheduled Task/Job: Cron](https://attack.mitre.org/techniques/T1053/003/)

The attacker plants a **cron job** so access survives logout and reboot.

## Detection (Wazuh)
| Rule | Description |
|------|-------------|
| 2832 | Crontab entry changed |

## Contents
- `json/` — the 2832 "Crontab entry changed" alert export(s)
