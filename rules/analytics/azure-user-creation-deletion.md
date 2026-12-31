# Azure user creation/deletion
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078); Account Manipulation (T1098)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-user-creation-deletion

## Description

A user in Azure was created or deleted.

## Attacker's goals

Gain persistence into the account.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
