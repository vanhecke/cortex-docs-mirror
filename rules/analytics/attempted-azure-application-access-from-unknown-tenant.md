# Attempted Azure application access from unknown tenant

ID: analytics/attempted-azure-application-access-from-unknown-tenant
Severity: Informational
Type: analytics_bioc
MITRE: Trusted Relationship (T1199)
Tactics: Initial Access (TA0001)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

A Microsoft Graph API was unsuccessfully executed by an Azure application from an unknown tenant.

## Goal

Abuse serverless services to execute code in cloud environments.

## Response

Validate the legitimacy of the tenant in question. Investigate any unusual activity originating from the application.

## Variation 1: Attempted Azure application access from an unusual tenant

Name: Attempted Azure application access from an unusual tenant
Severity: Medium

## Variation 2: Azure application access from unknown tenant

Name: Azure application access from unknown tenant
Severity: Low
Description: A Microsoft Graph API was executed by an Azure application from an unknown tenant.
