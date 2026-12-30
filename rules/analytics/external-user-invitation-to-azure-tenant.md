# External user invitation to Azure tenant

ID: analytics/external-user-invitation-to-azure-tenant
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

An external user was invited to Azure tenant.

## Goal

Gain unauthorized access to the tenant.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
