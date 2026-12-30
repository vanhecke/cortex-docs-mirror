# Microsoft SharePoint enumeration activity

ID: analytics/microsoft-sharepoint-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

The Microsoft Graph API was used to enumerate Microsoft SharePoint sites in an Azure tenant.

## Goal

To extract sensitive information stored in Microsoft SharePoint.

## Response

Determine which SharePoint sites were enumerated and whether they contained any sensitive information. Investigate the identity following actions.
