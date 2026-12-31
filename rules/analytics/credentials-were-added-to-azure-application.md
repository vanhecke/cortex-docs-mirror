# Credentials were added to Azure application
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/credentials-were-added-to-azure-application

## Description

Credentials were added to an Azure application.

## Attacker's goals

An attacker can establish a backdoor in the application by adding additional credentials to it, such as secrets or certificates.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
