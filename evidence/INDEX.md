# 🗂️ Evidence Index — Home SOC Lab (Wazuh)

All collected evidence, organized by attack stage. Each stage maps to a MITRE ATT&CK
technique and the Wazuh rule(s) that detected it.

> **Environment:** Kali attacker (10.0.0.200) → Ubuntu target (10.0.0.134, agent reports as 10.0.0.133) → Wazuh manager (10.0.0.170)

| Stage | Folder | What it shows | Wazuh Rule | MITRE |
|-------|--------|---------------|------------|-------|
| Setup | `00_SETUP/` | Wazuh agent active + auditd log wired into agent config | — | — |
| Recon | `01_RECON/` | nmap port scans of target & server (SSH/22 open) | not alerted* | T1046 |
| Brute Force | `02_BRUTE_FORCE/` | Hydra SSH brute force + correlation alert | 5710/5716/5720, **40112** | T1110 |
| Initial Access | `03_INITIAL_ACCESS/` | Successful SSH login after failures | 5715 | T1021.004 |
| Privilege Escalation | `04_PRIVILEGE_ESCALATION/` | Sudo to root detected | 5402 | T1548.003 |
| Execution / Discovery | `05_EXECUTION_DISCOVERY/` | auditd capture of `id`, `cat /etc/passwd`, `/etc/shadow`, `getent` | auditd `execve`** | T1059.004 / T1087 |
| Persistence | `06_PERSISTENCE/` | Crontab entry created | 2832 | T1053.003 |
| Defense Evasion | `07_DEFENSE_EVASION/` | `truncate` wipes `/var/log/auth.log` | 5402 | T1070.002 |

\* Port scans don't write to host logs, so a log-based agent doesn't alert on them — a Suricata/NIDS layer would. Noted as a known visibility gap.

\*\* Commands are recorded by auditd for forensic review; raising them as real-time alerts would need a custom Wazuh rule.

## Key findings
- **40112** correlation rule automatically tied the failed-login burst + success into one "brute force succeeded" finding (same source IP).
- Attacker read **`/etc/shadow`** (password hash file) during discovery — a high-value target.
- Attacker wiped `/var/log/auth.log` to cover tracks, **but Wazuh had already shipped the logs to the manager** — evidence survived, and the wipe command itself was caught. This is the core value of centralized logging.

## ⚠️ Sensitive files
Files prefixed `SENSITIVE_` contain a real credential and should NOT stay in a public repo.
See `SECURITY_WARNING.md`. A redacted version (`hydra_result_REDACTED.txt`) is provided to use instead.
