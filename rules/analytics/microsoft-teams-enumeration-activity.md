# Microsoft Teams enumeration activity

ID: analytics/microsoft-teams-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Microsoft Teams

The Microsoft Graph API was used to enumerate Microsoft Teams channels in an Azure tenant.

## Goal

To extract sensitive information stored in Microsoft Teams.

## Response

Determine which Teams channels were enumerated and whether they contained any sensitive information. Investigate the identity following actions.
