# Azure Service principal/Application creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-service-principal-application-creation

## Description

An Azure Service principal/Application was created.

## Attacker's goals

To gain persistent access and elevate privileges within the environment.

## Investigative actions

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
