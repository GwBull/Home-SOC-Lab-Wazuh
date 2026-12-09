# 05 — Execution & Discovery

**MITRE:** [T1059.004 — Unix Shell](https://attack.mitre.org/techniques/T1059/004/) · [T1087 — Account Discovery](https://attack.mitre.org/techniques/T1087/) · [T1003 — OS Credential Dumping](https://attack.mitre.org/techniques/T1003/)

Inside the session the attacker enumerates the host: `id`, `cat /etc/passwd`, `getent`, `netstat`, `ps`, and reads **`/etc/shadow`** (password hashes — credential access).

## Detection
Every command is captured by **auditd** (`execve`, key=`exec`). Raising these as real-time alerts would require a tuned Wazuh rule; the raw forensic records are included here.

## Contents
- `screenshots/` — `ausearch -k exec` capturing the commands
- `logs/` — auditd command evidence + a cleaned command summary
