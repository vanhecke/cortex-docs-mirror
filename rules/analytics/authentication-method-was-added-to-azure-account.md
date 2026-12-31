# Authentication method was added to Azure account
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Modify Authentication Process (T1556)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/authentication-method-was-added-to-azure-account

## Description

A new authentication method was added to an Azure AD user.

## Attacker's goals

Establish a backdoor for persistent access.

## Investigative actions

Review recent authentication attempts and access logs to detect any unauthorized activities or potential misuse of the newly added authentication method. Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
