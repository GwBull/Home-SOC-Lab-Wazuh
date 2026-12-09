# 00 — Lab Setup

Baseline proving the monitoring pipeline works **before** any attack is run.

**Target:** Ubuntu endpoint `10.0.0.134` · **SIEM:** Wazuh manager `10.0.0.170`

## What this shows
- The Wazuh agent registered and **Active** in the dashboard
- The `wazuh-agent` service running on the host
- `ossec.conf` configured with the auditd `localfile` block so command-level telemetry reaches Wazuh

## Contents
- `screenshots/` — agent Active, service status, ossec.conf audit config

_No MITRE technique — this is environment setup._
