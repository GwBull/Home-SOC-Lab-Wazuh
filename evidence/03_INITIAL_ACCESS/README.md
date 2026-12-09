# 03 — Initial Access

**MITRE:** [T1021.004 — Remote Services: SSH](https://attack.mitre.org/techniques/T1021/004/)

The brute force lands — a successful SSH login from the **same source IP** that generated the failures.

## Detection (Wazuh)
| Rule | Description |
|------|-------------|
| 5715 | sshd: authentication success |
| 5501 | PAM: login session opened |

## Contents
- `screenshots/` — the successful SSH session + the Wazuh 5715 alert
- `json/` — 5715 success and PAM session alert exports
