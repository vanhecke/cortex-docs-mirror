# Unusual resource access by Azure application

ID: analytics/unusual-resource-access-by-azure-application
Severity: Low
Type: analytics_bioc
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

An Azure application had interacted with an unusual resource using the Microsoft Graph API.

## Goal

Abuse applications to gain access to the Azure tenant.

## Response

Verify whether the application is intended to use the resource in question. Investigate any unusual activity originating from the application.

## Variation 1: Suspicious resource access by Azure application

Name: Suspicious resource access by Azure application
