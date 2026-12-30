# Google Workspace automation was created

ID: analytics/google-workspace-automation-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter (T1059), Event Triggered Execution (T1546), Automated Exfiltration (T1020)
Tactics: Execution (TA0002), Persistence (TA0003), Exfiltration (TA0010)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

Google Workspace automation was created.

## Goal

Adversaries may create automations to maintain persistence, execute malicious code, or exfiltrate data automatically.

## Response

Verify if the automation creation was authorized and expected for this user. Investigate the automation logic to determine if it is malicious. Investigate other suspicious activities performed by the user around the same timeframe.

## Variation 1: Google Workspace automation was created for a public document

Name: Google Workspace automation was created for a public document
Severity: Low
Description: Google Workspace automation was created. The document that the automation was created for is publicly shared.
