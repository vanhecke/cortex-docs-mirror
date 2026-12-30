# Azure Automation Webhook creation

ID: analytics/azure-automation-webhook-creation
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log
Modules: Cloud

Azure Automation Webhook can be used to pass a payload with specific attributes to run a malicious Runbook.

## Goal

Persistence using a valid account.

## Response

Check the identity actions prior/after the webhook creation.* Find which Runbook was executed using the webhook.
