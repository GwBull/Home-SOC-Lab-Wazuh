# 🛡️ Home SOC Lab — Wazuh (Linux Endpoint Monitoring)

**👤 By: George Bull** · [GitHub](https://github.com/GwBull)

A home-built Security Operations Center (SOC) lab for hands-on detection
engineering, log analysis, and threat hunting. Built on Wazuh with a Linux
endpoint, auditd telemetry, and detections mapped to MITRE ATT&CK. 🐧🔍

## GitHub Directory
| Folder | Explanation |
|--------|-------------|
| [Reports](Reports/) | Created simulated reports to show each step of the process |
| [Resources](Resources/) | Some resources used for the tools that were used within the lab |
| [Evidence](evidence/) | Pictures of the SIEM proving evidence |
| [Detection Rules XML](DetectionRulesXML/) | Custom Wazuh detection rules (XML) I wrote to close detection gaps, mapped to MITRE ATT&CK |

## 🧰 Technology Stack & Tools

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-00A9E0?style=for-the-badge&logo=wazuh&logoColor=white)
![XML](https://img.shields.io/badge/Xml-FF0000?style=for-the-badge&logo=Xml)

## 📋 Overview

This lab simulates an attack against a monitored Linux endpoint and detects
each stage in Wazuh. It covers the full chain: initial access via SSH brute
force, successful compromise, host reconnaissance, persistence, and defense
evasion through log tampering.

## 📋 Scenario Example

A public-facing Ubuntu server (10.0.0.134) runs an internal tool and has SSH exposed. It's supposed to be locked down, but the account being used was left with a weak password during a rushed deployment last quarter. Nobody circled back to fix it.

## 🗺️ Attack Flow

```
Kali Linux
10.0.0.101
     │
     │ Brute Force SSH
     ▼
Linux Ubuntu
10.0.0.134
     │
     ▼
Wazuh Agent
     │
     ▼
Wazuh Manager
     │
     ▼
Wazuh Dashboard
```

## 📋 Hardware Used
| Host | Hardware |
|------|----------|
| 🖥️ Ubuntu Server | Raspberry Pi 16GB running Ubuntu Server 26.04.1 |
| 💀 Kali Linux | VirtualBox VM 4 cores / 8GB DDR5 RAM |
| 🎯 Ubuntu | Raspberry Pi 5 4GB running Ubuntu Desktop 26.04.1 |

## 🗺️ Architecture

| Host | Role | IP |
|------|------|----|
| 🖥️ Ubuntu Server | Wazuh Manager + Dashboard | 10.0.0.170 |
| 💀 Kali Linux | Attacker (attack simulation) | 10.0.0.101 |
| 🎯 Ubuntu | Target endpoint (auditd + agent) | 10.0.0.134 |

## 🧩 Components

- **Wazuh** — SIEM, log collection, and detection
- **auditd** — Linux endpoint telemetry (process execution, file changes)
- **OpenSSH** — remote access and brute-force target surface
- **Kali Linux** — attack simulation
- **MITRE ATT&CK** — detection mapping
- **VirtualBox** — virtualization
- **Hydra** — brute force tool
- **nmap** — network discovery tool

## ⚔️ Attack Chain & Detections

| # | Technique | Attacker Action | Log Source | MITRE | Evidence |
|---|-----------|-----------------|------------|-------|----------|
| 1 | 🔨 SSH brute force | Repeated failed logins | /var/log/auth.log | [T1110](https://attack.mitre.org/techniques/T1110/) | [02_BRUTE_FORCE](evidence/02_BRUTE_FORCE/) |
| 2 | 🔑 Valid account | Successful SSH login | /var/log/auth.log | [T1021.004](https://attack.mitre.org/techniques/T1021/004/) | [03_INITIAL_ACCESS](evidence/03_INITIAL_ACCESS/) |
| 3 | 🐚 Command execution | Suspicious shell commands | auditd (execve) | [T1059.004](https://attack.mitre.org/techniques/T1059/004/) | [05_EXECUTION_DISCOVERY](evidence/05_EXECUTION_DISCOVERY/) |
| 4 | 🕵️ Account discovery | `cat /etc/passwd`, `id`, `getent` | auditd | [T1087](https://attack.mitre.org/techniques/T1087/) | [05_EXECUTION_DISCOVERY](evidence/05_EXECUTION_DISCOVERY/) |
| 5 | 📌 Persistence | Malicious cron job / systemd timer | auditd | [T1053.003](https://attack.mitre.org/techniques/T1053/003/) | [06_PERSISTENCE](evidence/06_PERSISTENCE/) |
| 6 | 🧹 Defense evasion | Clearing / tampering with logs | auditd | [T1070.002](https://attack.mitre.org/techniques/T1070/002/) | [07_DEFENSE_EVASION](evidence/07_DEFENSE_EVASION/) |

## 🔗 Correlation

Alerts are correlated by source IP, target user, timestamps, and process
relationships to reconstruct the full intrusion as a single incident.

## 🚨 Incident Response Steps

1. Validate the suspicious SSH session and source IP.
2. Terminate the active session and lock the compromised account.
3. Review command history and the auditd process tree.
4. Inspect and remove attacker-created cron jobs / timers.
5. Preserve logs and relevant artifacts as evidence.

## 📸 Visual Walkthrough

A key screenshot from each stage. Full evidence (every screenshot + the raw JSON
and logs behind it) lives in each [evidence](evidence/) stage folder.

### 🔧 Setup — Agent reporting into the Wazuh dashboard
![Agent active in dashboard](evidence/00_SETUP/screenshots/agent_active_in_dashboard.png)

### 🔍 Recon · [T1046](https://attack.mitre.org/techniques/T1046/)
nmap scan of the target's SSH service (port 22).
![nmap scan of target port 22](evidence/01_RECON/screenshots/nmap_target_10.0.0.134_port22.png)

### 🔨 Brute Force · [T1110](https://attack.mitre.org/techniques/T1110/)
Hydra SSH attack caught by Wazuh rule **40112** (correlated auth failures).
![Wazuh 40112 correlation hit](evidence/02_BRUTE_FORCE/screenshots/wazuh_40112_correlation_hit.png)

### 🔑 Initial Access · [T1021.004](https://attack.mitre.org/techniques/T1021/004/)
Successful SSH login after the crack; PAM session opened.
![Successful SSH login](evidence/03_INITIAL_ACCESS/screenshots/ssh_successful_login.png)

### ⬆️ Privilege Escalation · [T1548.003](https://attack.mitre.org/techniques/T1548/003/)
Sudo to root — Wazuh rule **5402**.
![Wazuh 5402 sudo to root](evidence/04_PRIVILEGE_E
