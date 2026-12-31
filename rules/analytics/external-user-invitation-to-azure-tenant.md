# External user invitation to Azure tenant
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/external-user-invitation-to-azure-tenant

## Description

An external user was invited to Azure tenant.

## Attacker's goals

Gain unauthorized access to the tenant.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
