# 07 — Defense Evasion

**MITRE:** [T1070.002 — Clear Linux or Mac System Logs](https://attack.mitre.org/techniques/T1070/002/)

The attacker wipes `/var/log/auth.log` (`truncate -s 0`) to destroy evidence of the intrusion.

## Detection (Wazuh)
- The `truncate` command was captured via **rule 5402** (sudo-to-root executing it).
- **Key insight:** Wazuh had already shipped the logs to the manager in real time — so the earlier SSH-attack evidence **survived** on the SIEM even though the local file was emptied, *and* the wipe itself was detected. This is the core argument for centralized logging.

## Contents
- `screenshots/` — auth.log before/after the wipe + the Wazuh detection
- `json/` — log-wipe / log-clearing alert exports
