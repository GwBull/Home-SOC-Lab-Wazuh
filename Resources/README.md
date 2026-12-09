# Resources — Attacker Tooling & Artifacts

This folder holds the **offensive-side artifacts** used to run the lab's attack chain
from the Kali box against the target (`10.0.0.134`). These are the inputs and outputs of
the attack — the *detection* evidence lives under [`/evidence`](../evidence).

## Contents

| File | What it is |
|------|------------|
| `hydra_password_list.txt` | Wordlist fed to Hydra for the SSH brute force |
| `HydraPasswordList.txt` | Alternate copy of the wordlist |
| `hydra_bruteforce.txt` | Raw Hydra output showing the cracked credential |
| `hydra_result_REDACTED.txt` | Same result with the password masked |
| `SENSITIVE_hydra_result.txt` | Hydra result with the cracked credential in clear text |

> **Note:** the target account uses a deliberately weak password (`password123`). That's
> intentional — the brute-force stage exists to show that weak, guessable credentials get
> cracked in seconds and to generate the Wazuh authentication-failure alerts. It's a
> throwaway lab account on an isolated box, not a real credential.

## Tool used

**Hydra** (`thc-hydra`) — a parallelized login brute-forcer:
```bash
hydra -l <user> -P hydra_password_list.txt ssh://10.0.0.134 -t 4 -V
```
Hydra tries each password in the list against SSH until one succeeds. A password that
appears in a common wordlist falls almost immediately — which is exactly why this stage
is the case for strong credentials, account lockout, and key-based auth.

## Takeaway

Weak passwords are the entry point for the rest of the chain (privilege escalation →
persistence → defense evasion). Everything downstream in this lab depends on that first
SSH login succeeding.
