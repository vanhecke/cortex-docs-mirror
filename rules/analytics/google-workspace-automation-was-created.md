# Google Workspace automation was created
Sev: Informational
Tactic: Execution (TA0002); Persistence (TA0003); Exfiltration (TA0010)
Tech: Command and Scripting Interpreter (T1059); Event Triggered Execution (T1546); Automated Exfiltration (T1020)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/google-workspace-automation-was-created

## Description

Google Workspace automation was created.

## Attacker's goals

Adversaries may create automations to maintain persistence, execute malicious code, or exfiltrate data automatically.

## Investigative actions

Verify if the automation creation was authorized and expected for this user. Investigate the automation logic to determine if it is malicious. Investigate other suspicious activities performed by the user around the same timeframe.

## Variations (fields that differ from the rule above)

### Google Workspace automation was created for a public document
Sev: Low

**Description:**
Google Workspace automation was created. The document that the automation was created for is publicly shared.
