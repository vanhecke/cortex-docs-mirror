# Azure Automation Account Creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-automation-account-creation

## Description

Azure Automation account was created. An attacker might create an account for persistence.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the identity that created the account and verify its activity.
