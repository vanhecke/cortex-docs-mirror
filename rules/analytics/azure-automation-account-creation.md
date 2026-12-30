# Azure Automation Account Creation

ID: analytics/azure-automation-account-creation
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log
Modules: Cloud

Azure Automation account was created. An attacker might create an account for persistence.

## Goal

Persistence using a valid account.

## Response

Check the identity that created the account and verify its activity.
