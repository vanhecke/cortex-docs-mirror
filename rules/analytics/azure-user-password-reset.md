# Azure user password reset

ID: analytics/azure-user-password-reset
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

The password of an Azure AD user was reset.

## Goal

An attacker may attempt to gain access to the account.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
