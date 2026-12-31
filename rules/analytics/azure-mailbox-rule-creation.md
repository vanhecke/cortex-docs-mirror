# Azure mailbox rule creation
Sev: Informational
Tactic: Collection (TA0009); Stealth (TA0005)
Tech: Email Collection: Email Forwarding Rule (T1114.003); Indicator Removal: Clear Mailbox Data (T1070.008)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-mailbox-rule-creation

## Description

A Mailbox rule in Azure was created.

## Attacker's goals

Intercept or exfiltrate sensitive information.

## Investigative actions

Investigate the rule's details and confirm its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised.

## Variations (fields that differ from the rule above)

### Unusual Azure mailbox rule creation
Sev: Low
