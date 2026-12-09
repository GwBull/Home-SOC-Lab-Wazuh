# 04 — Privilege Escalation

**MITRE:** [T1548.003 — Sudo and Sudo Caching](https://attack.mitre.org/techniques/T1548/003/) · [T1136 — Create Account](https://attack.mitre.org/techniques/T1136/)

The compromised account escalates to **root** (`sudo su -`) and establishes a privileged backdoor account.

## Detection (Wazuh)
| Rule | Description |
|------|-------------|
| 5402 | Successful sudo to ROOT executed |
| — | New user added / added to sudo group / password set |

## Contents
- `screenshots/` — sudo-to-root in the session + the Wazuh 5402 alert
- `json/` — Sudo.to.Root, User.Created, User.Group.Created, Changed.Password
