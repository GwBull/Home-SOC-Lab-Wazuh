# Reports — Incident Response Documentation

This folder holds the **reporting side** of the lab — the templates and write-ups used to
document an incident the way a SOC analyst would, rather than the raw attack evidence
(which lives in [`/evidence`](../evidence)).

## Contents

| File | What it is |
|------|------------|
| `HOME_SOC_LAB_Blank_Incident_Response_Form.pdf` | Blank incident-response (IR) form — fill one out per detected incident |

## How to use the IR form

For each attack stage detected in Wazuh, an analyst would open a new copy of the form and
record:

- **What was detected** — the alert, rule ID, and timestamp
- **Affected host(s)** — e.g. the target endpoint `10.0.0.134`
- **MITRE ATT&CK technique** — e.g. T1110 (Brute Force)
- **Impact** — what the attacker achieved
- **Response actions** — how it would be contained, eradicated, and recovered

This turns raw SIEM alerts into the structured documentation an incident actually produces,
which is the real job behind the detections in `/evidence`.
