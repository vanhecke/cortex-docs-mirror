# OneDrive folder creation
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data Staged: Remote Data Staging (T1074.002)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/onedrive-folder-creation

## Description

A folder was created in OneDrive using Microsoft Graph API.

## Attacker's goals

Establish persistence or prepare for data exfiltration by creating a storage location in OneDrive via the Microsoft Graph API, enabling them to later upload or manipulate files undetected.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
