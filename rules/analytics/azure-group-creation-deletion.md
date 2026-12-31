# Azure group creation/deletion
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078); Account Manipulation (T1098)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-group-creation-deletion

## Description

A group in Azure was created or deleted.

## Attacker's goals

Gain persistence to the environment.

## Investigative actions

Check group's assigned roles. Check which members were added to the group.
