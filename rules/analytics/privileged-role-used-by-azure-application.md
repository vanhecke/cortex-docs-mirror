# Privileged role used by Azure application

ID: analytics/privileged-role-used-by-azure-application
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003)
Tactics: Privilege Escalation (TA0004)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

An Azure application with high-level API permissions invoked a request to the Microsoft Graph API.

## Goal

Leverage high-level permissions to gain persistence and access to sensitive information.

## Response

Check the application's role designation in the organization. Look for any unusual behavior originated from the suspected application.
