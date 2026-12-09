# Resources — Attacker Tooling & Artifacts

This folder holds the **offensive-side artifacts** used to run the lab's attack chain
from the Kali box (`10.0.0.200`) against the target (`10.0.0.134`). These are the inputs
and outputs of the attack — the *detection* evidence lives under [`/evidence`](../evidence).

## Contents

| File | What it is |
|------|------------|
| `hydra_password_list.txt` | Small wordlist fed to Hydra for the SSH brute force |
| `HydraPasswordList.txt` | Alternate copy of the wordlist |
| `hydra_result_REDACTED.txt` | Hydra crack result with the password **redacted** — safe to share |
| `hydra_bruteforce.txt` | ⚠️ Raw Hydra output — **contains a real cracked credential** |
| `SENSITIVE_hydra_result.txt` | ⚠️ Hydra result — **contains a real cracked credential** |

## Tool used

**Hydra** (`thc-hydra`) — a parallelized login brute-forcer. Example run:
```bash
hydra -l <user> -P hydra_password_list.txt ssh://10.0.0.134 -t 4 -V
```
Hydra tries each password in the list against SSH until one succeeds. Weak/reused
passwords that appear in a wordlist fall quickly — which is the entire point of the
brute-force stage and the case for strong credentials + lockout policies.

## ⚠️ Security note

Files marked **SENSITIVE** / `hydra_bruteforce.txt` contain a **real password** that was
cracked during testing. **Remove these and rotate the affected account's password before
making the repository public.** Use the redacted version (`hydra_result_REDACTED.txt`) or
run the attack against a throwaway account so no real credential is ever exposed.
