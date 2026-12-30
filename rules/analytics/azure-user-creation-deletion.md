# Azure user creation/deletion

ID: analytics/azure-user-creation-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A user in Azure was created or deleted.

## Goal

Gain persistence into the account.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
