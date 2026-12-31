# An Azure application reached a throttling API rate
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: Azure Audit Log; Microsoft Graph Logs
DetMods: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-application-reached-a-throttling-api-rate

## Description

An Azure application has executed a high volume of Microsoft Graph API calls, causing a throttling error.

## Attacker's goals

Enumerate cloud services in an Azure tenant.

## Investigative actions

Check the application's role designation in the organization. Look for any unusual behavior originated from the suspected application.

## Variations (fields that differ from the rule above)

### An Azure application reached an unusual throttling API rate

### An Azure application reached an unusual throttling API rate
Sev: Low
