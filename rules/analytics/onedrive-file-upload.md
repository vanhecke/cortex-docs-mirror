# OneDrive file upload
Sev: Informational
Tactic: Resource Development (TA0042)
Tech: Stage Capabilities (T1608); Stage Capabilities: Upload Malware (T1608.001)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/onedrive-file-upload

## Description

A file was uploaded to OneDrive using Microsoft Graph API.

## Attacker's goals

Establish persistence by uploading files to OneDrive, potentially using it as a staging area for further malicious activities.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
