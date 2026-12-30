# Authentication method was added to Azure account

ID: analytics/authentication-method-was-added-to-azure-account
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A new authentication method was added to an Azure AD user.

## Goal

Establish a backdoor for persistent access.

## Response

Review recent authentication attempts and access logs to detect any unauthorized activities or potential misuse of the newly added authentication method. Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
