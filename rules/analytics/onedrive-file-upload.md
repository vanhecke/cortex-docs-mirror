# OneDrive file upload

ID: analytics/onedrive-file-upload
Severity: Informational
Type: analytics_bioc
MITRE: Stage Capabilities (T1608), Stage Capabilities: Upload Malware (T1608.001)
Tactics: Resource Development (TA0042)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A file was uploaded to OneDrive using Microsoft Graph API.

## Goal

Establish persistence by uploading files to OneDrive, potentially using it as a staging area for further malicious activities.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
