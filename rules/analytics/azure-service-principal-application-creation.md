# Azure Service principal/Application creation

ID: analytics/azure-service-principal-application-creation
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

An Azure Service principal/Application was created.

## Goal

To gain persistent access and elevate privileges within the environment.

## Response

Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
