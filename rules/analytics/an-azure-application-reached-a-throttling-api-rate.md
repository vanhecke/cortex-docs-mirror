# An Azure application reached a throttling API rate

ID: analytics/an-azure-application-reached-a-throttling-api-rate
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

An Azure application has executed a high volume of Microsoft Graph API calls, causing a throttling error.

## Goal

Enumerate cloud services in an Azure tenant.

## Response

Check the application's role designation in the organization. Look for any unusual behavior originated from the suspected application.

## Variation 1: An Azure application reached an unusual throttling API rate

Name: An Azure application reached an unusual throttling API rate

## Variation 2: An Azure application reached an unusual throttling API rate

Name: An Azure application reached an unusual throttling API rate
Severity: Low
