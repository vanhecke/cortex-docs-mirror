# Microsoft OneDrive enumeration activity

ID: analytics/microsoft-onedrive-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

The Microsoft Graph API was used to enumerate Microsoft OneDrive items.

## Goal

To extract sensitive information stored in Microsoft OneDrive.

## Response

Determine which OneDrive files were enumerated and whether they contained any sensitive information. Investigate the identity following actions.
