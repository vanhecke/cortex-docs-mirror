# Azure conditional access policy creation or modification

ID: analytics/azure-conditional-access-policy-creation-or-modification
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process: Conditional Access Policies (T1556.009)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs, Non-Human Identity Analytics

An Azure conditional access policy was created or modified.

## Goal

Bypass authentication controls.

## Response

Investigate the rule's details and confirm its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised.
