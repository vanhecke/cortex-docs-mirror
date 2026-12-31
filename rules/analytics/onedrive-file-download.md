# OneDrive file download
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories (T1213)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/onedrive-file-download

## Description

A file was downloaded from OneDrive using the Microsoft Graph API.

## Attacker's goals

Exfiltrate sensitive data by downloading files from OneDrive.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
