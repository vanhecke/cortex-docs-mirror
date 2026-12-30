# OneDrive folder creation

ID: analytics/onedrive-folder-creation
Severity: Informational
Type: analytics_bioc
MITRE: Data Staged: Remote Data Staging (T1074.002)
Tactics: Collection (TA0009)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A folder was created in OneDrive using Microsoft Graph API.

## Goal

Establish persistence or prepare for data exfiltration by creating a storage location in OneDrive via the Microsoft Graph API, enabling them to later upload or manipulate files undetected.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
