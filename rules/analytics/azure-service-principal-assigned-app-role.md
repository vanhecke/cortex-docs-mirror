# Azure service principal assigned app role

ID: analytics/azure-service-principal-assigned-app-role
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics

An identity assigned an app role (permissions) to a service principal.

## Goal

An attacker may add roles to service principals that will allow them to access sensitive information and perform other actions.

## Response

Check if the added service principle is new to the organization. Check whether the account that added the app role is supposed to perform such actions. Check for possible logins and actions from the service principle with the role. Follow further actions done by the application and the assigner.
