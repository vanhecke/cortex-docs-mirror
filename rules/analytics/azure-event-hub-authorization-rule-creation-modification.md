# Azure Event Hub Authorization rule creation/modification

ID: analytics/azure-event-hub-authorization-rule-creation-modification
Severity: Informational
Type: analytics_bioc
MITRE: External Remote Services (T1133)
Tactics: Persistence (TA0003)
Data sources: Azure Audit Log
Modules: Cloud

An authorization rule is bound with specific rights, once created within a namespace, which has management permissions.

## Goal

Persistence using the created/updated rule.

## Response

Check the identity that created/updated the authorization rule. What actions were taken using the rule.
