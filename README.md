# 🛡️ Home SOC Lab — Wazuh (Linux Endpoint Monitoring)

**👤 By: George Bull ** · [GitHub](https://github.com/GwBull)

A home-built Security Operations Center (SOC) lab for hands-on detection
engineering, log analysis, and threat hunting. Built on Wazuh with a Linux
endpoint, auditd telemetry, and detections mapped to MITRE ATT&CK. 🐧🔍

## 📋 Overview

This lab simulates an attack against a monitored Linux endpoint and detects
each stage in Wazuh. It covers the full chain: initial access via SSH brute
force, successful compromise, host reconnaissance, persistence, and defense
evasion through log tampering.

## 📋 Scenario Example 

A public-facing Ubuntu server (10.0.0.134) runs an internal tool and has SSH exposed. It's supposed to be locked down, but a service account, labuser, was left with a weak password during a rushed deployment last quarter. Nobody circled back to fix it

## 📋 Hardware Used 
| Host          | Hardware                            
|---------------|----------------------------------|
| 🖥️ Ubuntu Server |Raspberry PI 16gb running Ubuntu server 26.04.1| 
| 💀 Kali Linux    | Virtual Box VM 4 cores/8gb DDR5 Ram  |
| 🎯 Ubuntu        | Raspberry PI 5 4gb Running Ubuntu Desktop 26.04.1| 


## 🗺️ Architecture

All VMs run on an isolated VirtualBox Host-Only network (192.168.56.0/24),
so attack traffic never touches the physical host or the internet.

| Host          | Role                             | IP              |
|---------------|----------------------------------|-----------------|
| 🖥️ Ubuntu Server | Wazuh Manager + Dashboard     | 10.0.0.170 |
| 💀 Kali Linux    | Attacker (attack simulation)  | 10.0.0.200  |
| 🎯 Ubuntu        | Target endpoint (auditd + agent) | 10.0.0.134 |

## 🧩 Components

- **Wazuh** — SIEM, log collection, and detection
- **auditd** — Linux endpoint telemetry (process execution, file changes)
- **OpenSSH** — remote access and brute-force target surface
- **Kali Linux** — attack simulation
- **MITRE ATT&CK** — detection mapping
- **VirtualBox** — virtualization

## ⚔️ Attack Chain & Detections

| # | Technique            | Attacker Action                     | Log Source         | MITRE      | Evidence |
|---|----------------------|-------------------------------------|--------------------|------------|----------|
| 1 | 🔨 SSH brute force   | Repeated failed logins              | /var/log/auth.log  | T1110      | [View](evidence/02_BRUTE_FORCE/) |
| 2 | 🔑 Valid account     | Successful SSH login                | /var/log/auth.log  | T1021.004  | [View](evidence/03_INITIAL_ACCESS/) |
| 3 | 🐚 Command execution | Suspicious shell commands           | auditd (execve)    | T1059.004  | [View](evidence/05_EXECUTION_DISCOVERY/) |
| 4 | 🕵️ Account discovery | `cat /etc/passwd`, `id`, `getent`   | auditd             | T1087      | [View](evidence/05_EXECUTION_DISCOVERY/) |
| 5 | 📌 Persistence       | Malicious cron job / systemd timer  | auditd             | T1053.003  | [View](evidence/06_PERSISTENCE/) |
| 6 | 🧹 Defense evasion   | Clearing / tampering with logs      | auditd             | T1070.002  | [View](evidence/07_DEFENSE_EVASION/) |

## 📂 Evidence

- [00 — Setup](evidence/00_SETUP/)
- [01 — Recon](evidence/01_RECON/)
- [02 — Brute Force](evidence/02_BRUTE_FORCE/)
- [03 — Initial Access](evidence/03_INITIAL_ACCESS/)
- [04 — Privilege Escalation](evidence/04_PRIVILEGE_ESCALATION/)
- [05 — Execution / Discovery](evidence/05_EXECUTION_DISCOVERY/)
- [06 — Persistence](evidence/06_PERSISTENCE/)
- [07 — Defense Evasion](evidence/07_DEFENSE_EVASION/)
- [📄 Full evidence index](evidence/INDEX.md)

## 🔗 Correlation

Alerts are correlated by source IP, target user, timestamps, and process
relationships to reconstruct the full intrusion as a single incident.

## 🚨 Incident Response Steps

1. Validate the suspicious SSH session and source IP.
2. Terminate the active session and lock the compromised account.
3. Review command history and the auditd process tree.
4. Inspect and remove attacker-created cron jobs / timers.
5. Preserve logs and relevant artifacts as evidence.

## 🏗️ Status

Work in progress — detections being built and documented stage by stage.
See `Reports/` for incident write-ups.
