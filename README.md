# AI SOC Analyst Co-Pilot — Alert Triage & SOAR Workbench

An interactive Security Operations Center (SOC) alert triage and incident containment simulation built to model Tier-1/Tier-2 SIEM investigation workflows, MITRE ATT&CK mapping, and SOAR playbook execution.

## Overview
SOC analysts must rapidly separate true-positive intrusions from authorized maintenance activity, map attacker behaviors to MITRE ATT&CK techniques, execute containment steps, and write concise shift handoff notes. This self-contained workbench simulates end-to-end alert investigation across Windows Active Directory, cloud infrastructure, identity logs, and network DNS telemetry.

## Simulated SIEM Alert Scenarios
- **ALT-1041 (Critical):** Anomalous Kerberos TGS Ticket Spike / SPN Enumeration (`MITRE T1558.003` — Kerberoasting via legacy RC4-HMAC encryption).
- **ALT-1042 (High):** AWS EC2 Instance Metadata Query from Public Web Tier (`MITRE T1552.005` — Server-Side Request Forgery targeting IMDSv1).
- **ALT-1043 (High):** Impossible Travel & Legacy IMAP4 Authentication Bypass (`MITRE T1078` — Valid Accounts / MFA bypass from Tor exit node).
- **ALT-1044 (Medium):** High-Entropy Subdomain DNS Tunneling Beacon (`MITRE T1071.004` — Covert C2 / exfiltration over DNS TXT queries).
- **ALT-1045 (Low):** Authenticated Vulnerability Scanner SMB Enumeration (`False Positive` — Verified authorized Nessus scan under approved change ticket `CHG-88412`).

## Key Capabilities
- **Normalized Raw Log Inspector:** Displays structured JSON telemetry, source/destination indicators, log sources, and UTC timestamps.
- **Automated Triage & MITRE ATT&CK Mapping:** Classifies True vs. False Positives with confidence context, maps adversary TTPs, and generates plain-English incident summaries.
- **Interactive SOAR Containment Checklist:** Tracks host isolation, credential/token revocation, DNS sinkholing, and IDS rule tuning steps.
- **Shift Handoff Ticket Generator:** Produces ready-to-copy Tier-2 escalation and closure notes for SOC ticketing queues.

## How to Run Locally
1. Download or clone this repository.
