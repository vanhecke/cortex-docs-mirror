# Azure mailbox rule creation

ID: analytics/azure-mailbox-rule-creation
Severity: Informational
Type: analytics_bioc
MITRE: Email Collection: Email Forwarding Rule (T1114.003), Indicator Removal: Clear Mailbox Data (T1070.008)
Tactics: Collection (TA0009), Stealth (TA0005)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A Mailbox rule in Azure was created.

## Goal

Intercept or exfiltrate sensitive information.

## Response

Investigate the rule's details and confirm its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised.

## Variation 1: Unusual Azure mailbox rule creation

Name: Unusual Azure mailbox rule creation
Severity: Low
