# Microsoft 365 storage services exfiltration activity
Sev: Low
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/microsoft-365-storage-services-exfiltration-activity

## Description

The Microsoft Graph API was used to download Microsoft OneDrive and SharePoint files.

## Attacker's goals

To extract sensitive information stored in Microsoft 365 storage services.

## Investigative actions

Determine which items were downloaded and whether they contained any sensitive information. Investigate the identity following actions.
