# 02 — Brute Force

**MITRE:** [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/)

Hydra is used from Kali to guess SSH passwords against the target. The burst of failed logins is followed by a success.

## Detection (Wazuh)
| Rule | Description |
|------|-------------|
| 5760 | sshd: authentication failed |
| 5763 | sshd: brute force trying to get access to the system |
| 5720 / 2502 | Multiple SSHD authentication failures |
| **40112** | Multiple authentication failures **followed by a success** (correlation) |

## Contents
- `screenshots/` — Hydra run, the Wazuh failure burst, 5763 + 40112 detail
- `json/` — raw alert exports (40112, 5760, 5763, brute_force_alert)

> Attacker tooling (Hydra output + wordlists) lives in the repo's top-level **`/Resources`** folder.
