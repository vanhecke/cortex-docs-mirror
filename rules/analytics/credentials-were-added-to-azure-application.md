# Credentials were added to Azure application

ID: analytics/credentials-were-added-to-azure-application
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

Credentials were added to an Azure application.

## Goal

An attacker can establish a backdoor in the application by adding additional credentials to it, such as secrets or certificates.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
