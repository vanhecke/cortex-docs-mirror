# Azure Automation Runbook Creation/Modification

ID: analytics/azure-automation-runbook-creation-modification
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Automation Runbook was being modified or created.

## Goal

Persistence using a valid account.

## Response

Check the identity and its actions after the modify/create action.
