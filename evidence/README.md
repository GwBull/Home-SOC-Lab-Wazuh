# Evidence — Attack Chain & Wazuh Detections

This folder is the heart of the lab: a full Linux attack chain run from Kali against the
target endpoint (`10.0.0.134`), with the **Wazuh detection** captured at every stage.
Each stage folder holds its own `screenshots/`, `json/` (exported Wazuh alerts), and
`logs/` (raw command/auditd evidence), plus a `README.md` explaining the attack, the
rule that caught it, and the MITRE ATT&CK technique.

Attacker: Kali Linux · Target: Ubuntu endpoint `10.0.0.134` · SIEM: Wazuh on `10.0.0.170`

## Stages

| # | Stage | MITRE ATT&CK | What happened | Key Wazuh rule(s) |
|---|-------|--------------|---------------|-------------------|
| 00 | [Setup](00_SETUP/) | — | Agent deployed, auditd wired into `ossec.conf` | — |
| 01 | [Recon](01_RECON/) | [T1046](https://attack.mitre.org/techniques/T1046/) | nmap scan of target SSH (port 22) | — |
| 02 | [Brute Force](02_BRUTE_FORCE/) | [T1110](https://attack.mitre.org/techniques/T1110/) | Hydra SSH password spray | 5760, 5763, 40112 |
| 03 | [Initial Access](03_INITIAL_ACCESS/) | [T1021.004](https://attack.mitre.org/techniques/T1021/004/) | Successful SSH login, PAM session opened | 5501, 5715 |
| 04 | [Privilege Escalation](04_PRIVILEGE_ESCALATION/) | [T1548.003](https://attack.mitre.org/techniques/T1548/003/), [T1136](https://attack.mitre.org/techniques/T1136/) | Sudo to root, new user + group created, password changed | 5402, 5901, 5902 |
| 05 | [Execution & Discovery](05_EXECUTION_DISCOVERY/) | [T1059.004](https://attack.mitre.org/techniques/T1059/004/), [T1087](https://attack.mitre.org/techniques/T1087/) | Shell commands + account/system discovery (auditd `execve`) | auditd `-k exec` |
| 06 | [Persistence](06_PERSISTENCE/) | [T1053.003](https://attack.mitre.org/techniques/T1053/003/) | Cron job planted for re-entry | 2832 |
| 07 | [Defense Evasion](07_DEFENSE_EVASION/) | [T1070.002](https://attack.mitre.org/techniques/T1070/002/) | Log truncation / wipe to cover tracks | 5402 |

## How to read a stage

1. Open the stage folder's `README.md` for the narrative and the detection logic.
2. `screenshots/` shows the attack and the matching Wazuh alert side by side.
3. `json/` holds the raw exported alert(s) — the ground truth behind each screenshot.
4. `logs/` holds raw command output / auditd evidence where an alert isn't the proof.

> Attacker tooling (wordlists, Hydra output) lives in [`/Resources`](../Resources).

---

# Visual Walkthrough

A key screenshot from each stage. Full evidence (every screenshot + the raw JSON and logs
behind it) is inside each stage folder above.

## 00 — Setup
Wazuh agent deployed on the target and reporting into the dashboard, with auditd wired in.

![Agent active in dashboard](00_SETUP/screenshots/agent_active_in_dashboard.png)
![Wazuh agent service running](00_SETUP/screenshots/wazuh_agent_service_running.png)

## 01 — Recon · [T1046](https://attack.mitre.org/techniques/T1046/)
nmap scan of the target's SSH service (port 22).

![nmap scan of target port 22](01_RECON/screenshots/nmap_target_10.0.0.134_port22.png)

## 02 — Brute Force · [T1110](https://attack.mitre.org/techniques/T1110/)
Hydra SSH password attack — caught by Wazuh rule **40112** (correlated auth failures).

![Wazuh 40112 correlation hit](02_BRUTE_FORCE/screenshots/wazuh_40112_correlation_hit.png)
![Wazuh 40112 rule detail](02_BRUTE_FORCE/screenshots/wazuh_40112_rule_detail.png)

## 03 — Initial Access · [T1021.004](https://attack.mitre.org/techniques/T1021/004/)
Successful SSH login after the crack; PAM session opened on the target.

![Successful SSH login](03_INITIAL_ACCESS/screenshots/ssh_successful_login.png)

## 04 — Privilege Escalation · [T1548.003](https://attack.mitre.org/techniques/T1548/003/), [T1136](https://attack.mitre.org/techniques/T1136/)
Sudo to root and a new user created — Wazuh rule **5402** on the privilege change.

![Wazuh 5402 sudo to root](04_PRIVILEGE_ESCALATION/screenshots/wazuh_5402_sudo_to_root.png)

## 05 — Execution & Discovery · [T1059.004](https://attack.mitre.org/techniques/T1059/004/), [T1087](https://attack.mitre.org/techniques/T1087/)
Shell commands and account/system discovery, captured via auditd `execve` logging.

![Discovery commands](05_EXECUTION_DISCOVERY/screenshots/Screenshot%202026-12-08%20212936.png)

## 06 — Persistence · [T1053.003](https://attack.mitre.org/techniques/T1053/003/)
Cron job planted for re-entry — Wazuh rule **2832** on the crontab change.
_(Screenshot pending — raw alert is in [`06_PERSISTENCE/json`](06_PERSISTENCE/json/).)_

<!-- ![Cron persistence](06_PERSISTENCE/screenshots/REPLACE_ME.png) -->

## 07 — Defense Evasion · [T1070.002](https://attack.mitre.org/techniques/T1070/002/)
Log truncation to cover tracks — the wipe itself generates an alert.

![Log wipe detected](07_DEFENSE_EVASION/screenshots/log.wipe.06.png)
