# OneDrive file download

ID: analytics/onedrive-file-download
Severity: Informational
Type: analytics_bioc
MITRE: Data from Information Repositories (T1213)
Tactics: Collection (TA0009)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A file was downloaded from OneDrive using the Microsoft Graph API.

## Goal

Exfiltrate sensitive data by downloading files from OneDrive.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
