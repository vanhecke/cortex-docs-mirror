# Azure permission delegation granted

ID: analytics/azure-permission-delegation-granted
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An identity delegated permissions to access a certain resource or application.

## Goal

Gain access to sensitive data.* Gain control over user accounts.

## Response

Check the user access logs for any suspicious activity.* Review the permissions granted and the scope of the permissions.

## Variation 1: Azure permission delegation granted by an Azure AD privileged user

Name: Azure permission delegation granted by an Azure AD privileged user
Severity: Low
