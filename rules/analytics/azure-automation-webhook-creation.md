# Azure Automation Webhook creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-automation-webhook-creation

## Description

Azure Automation Webhook can be used to pass a payload with specific attributes to run a malicious Runbook.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the identity actions prior/after the webhook creation.* Find which Runbook was executed using the webhook.
