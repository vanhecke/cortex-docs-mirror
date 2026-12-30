# Mailbox enumeration activity by Azure application

ID: analytics/mailbox-enumeration-activity-by-azure-application
Severity: Informational
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

Microsoft Graph API was used to enumerate mailboxes in Azure tenant.

## Goal

To extract sensitive information stored in mailboxes.

## Response

Determine which mailboxes were enumerated and whether they contained any sensitive information. Investigate the identity following actions.

## Variation 1: Mailbox enumeration activity by Azure user

Name: Mailbox enumeration activity by Azure user
Description: Microsoft Graph API was used by a user to enumerate mailboxes.
