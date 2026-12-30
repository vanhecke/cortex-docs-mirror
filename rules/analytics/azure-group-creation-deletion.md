# Azure group creation/deletion

ID: analytics/azure-group-creation-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A group in Azure was created or deleted.

## Goal

Gain persistence to the environment.

## Response

Check group's assigned roles. Check which members were added to the group.
