# Azure application URI modification

ID: analytics/azure-application-uri-modification
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Use Alternate Authentication Material (T1550)
Tactics: Persistence (TA0003), Lateral Movement (TA0008)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An identity added or updated an Azure application's URI.

## Goal

An attacker may add certificates or modify authentication methods of an application to authenticate as the application.

## Response

Check whether the account that modified the URI is supposed to perform such actions. Check for possible logins from the application modified. Check for possible account consents or credential changes regarding the application. Follow further actions done by the application.

## Variation 1: Suspicious Azure application URI modification

Name: Suspicious Azure application URI modification
Severity: Low
