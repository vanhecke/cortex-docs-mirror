# Microsoft OneDrive enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/microsoft-onedrive-enumeration-activity

## Description

The Microsoft Graph API was used to enumerate Microsoft OneDrive items.

## Attacker's goals

To extract sensitive information stored in Microsoft OneDrive.

## Investigative actions

Determine which OneDrive files were enumerated and whether they contained any sensitive information. Investigate the identity following actions.
