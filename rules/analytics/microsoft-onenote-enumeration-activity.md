# Microsoft OneNote enumeration activity

ID: analytics/microsoft-onenote-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

The Microsoft Graph API was used to enumerate Microsoft OneNote items.

## Goal

To extract sensitive information stored in Microsoft OneNote.

## Response

Determine which OneNote items were enumerated and whether they contained any sensitive information. Investigate the identity following actions.
