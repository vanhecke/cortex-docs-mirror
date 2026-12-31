# Owner was added to Azure application
Sev: Informational
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/owner-was-added-to-azure-application

## Description

An Owner was added to an Azure application.

## Attacker's goals

Gain administrative control and manipulate the application's permissions and settings.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
