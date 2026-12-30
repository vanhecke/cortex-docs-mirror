# Owner was added to Azure application

ID: analytics/owner-was-added-to-azure-application
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

An Owner was added to an Azure application.

## Goal

Gain administrative control and manipulate the application's permissions and settings.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
