# Google Workspace organizational unit was modified

ID: analytics/google-workspace-organizational-unit-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A Google Workspace admin modified an organizational unit.

## Goal

Adversaries may change the organizational unit the user belongs to, so they could inherit permissions for applications and resources that were inaccessible before.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account.
