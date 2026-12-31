# Azure user password reset
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078); Account Manipulation (T1098)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-user-password-reset

## Description

The password of an Azure AD user was reset.

## Attacker's goals

An attacker may attempt to gain access to the account.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
