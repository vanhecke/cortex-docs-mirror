# Mailbox enumeration activity by Azure application
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/mailbox-enumeration-activity-by-azure-application

## Description

Microsoft Graph API was used to enumerate mailboxes in Azure tenant.

## Attacker's goals

To extract sensitive information stored in mailboxes.

## Investigative actions

Determine which mailboxes were enumerated and whether they contained any sensitive information. Investigate the identity following actions.

## Variations (fields that differ from the rule above)

### Mailbox enumeration activity by Azure user

**Description:**
Microsoft Graph API was used by a user to enumerate mailboxes.
