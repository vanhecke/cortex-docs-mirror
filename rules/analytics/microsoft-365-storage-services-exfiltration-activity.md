# Microsoft 365 storage services exfiltration activity

ID: analytics/microsoft-365-storage-services-exfiltration-activity
Severity: Low
Type: analytics
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

The Microsoft Graph API was used to download Microsoft OneDrive and SharePoint files.

## Goal

To extract sensitive information stored in Microsoft 365 storage services.

## Response

Determine which items were downloaded and whether they contained any sensitive information. Investigate the identity following actions.
