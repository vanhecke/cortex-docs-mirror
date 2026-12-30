# Unusual access to Microsoft 365 storage services

ID: analytics/unusual-access-to-microsoft-365-storage-services
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

Unusual access was detected to a Microsoft 365 storage service.

## Goal

Extract sensitive information stored in Microsoft 365 storage services.

## Response

Determine which items were accessed. Identify whether they contained any sensitive information. Check for signs of a compromised identity, such as abnormal login activity or unusual behavior. Verify if the identity is authorized to access these drives. Monitor the identity for any further suspicious actions.

## Variation 1: Unusual access to Microsoft 365 storage services from an uncommon IP

Name: Unusual access to Microsoft 365 storage services from an uncommon IP
Severity: Low
