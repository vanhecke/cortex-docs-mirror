# Unusual resource access by Azure application
Sev: Low
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-resource-access-by-azure-application

## Description

An Azure application had interacted with an unusual resource using the Microsoft Graph API.

## Attacker's goals

Abuse applications to gain access to the Azure tenant.

## Investigative actions

Verify whether the application is intended to use the resource in question. Investigate any unusual activity originating from the application.

## Variations (fields that differ from the rule above)

### Suspicious resource access by Azure application
