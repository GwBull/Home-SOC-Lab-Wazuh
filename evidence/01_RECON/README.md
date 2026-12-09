# 01 — Reconnaissance

**MITRE:** [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/)

The attacker (Kali `10.0.0.200`) port-scans the target with `nmap` to find exposed services.

## Detection
**None — and that's the point.** Port scans don't write to host logs, so a log-based agent is blind to them. Searching Wazuh for the scan's source IP returns no results. A network IDS (e.g. Suricata) would be required to see this. Documented here as a known **visibility gap**.

## Contents
- `screenshots/` — `nmap -sV` of the target and Wazuh server (SSH/22 open), plus Wazuh showing **no alert** for the scan
