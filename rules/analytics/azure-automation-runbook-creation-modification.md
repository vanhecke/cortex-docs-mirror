# Azure Automation Runbook Creation/Modification
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-automation-runbook-creation-modification

## Description

An Azure Automation Runbook was being modified or created.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the identity and its actions after the modify/create action.
