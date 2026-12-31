# Unusual access to Microsoft 365 storage services
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-access-to-microsoft-365-storage-services

## Description

Unusual access was detected to a Microsoft 365 storage service.

## Attacker's goals

Extract sensitive information stored in Microsoft 365 storage services.

## Investigative actions

Determine which items were accessed. Identify whether they contained any sensitive information. Check for signs of a compromised identity, such as abnormal login activity or unusual behavior. Verify if the identity is authorized to access these drives. Monitor the identity for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Unusual access to Microsoft 365 storage services from an uncommon IP
Sev: Low
