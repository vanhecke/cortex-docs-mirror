# Uncommon increase in Azure Microsoft Graph API request sizes
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol (T1048)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/uncommon-increase-in-azure-microsoft-graph-api-request-sizes

## Description

An identity executed multiple Microsoft Graph actions, leading to an uncommon increase in API request sizes.

## Attacker's goals

Exfiltrate data over Microsoft Graph API.

## Investigative actions

Check the identity's role designation in the organization. Check if there are additional calls executed by the identity.

## Variations (fields that differ from the rule above)

### Unusual Azure high-volume data transfer
Sev: Medium

### Suspicious Azure data transfer by identity
Sev: Medium

### Unusual data transfer from multiple Azure tenants
Sev: Low
