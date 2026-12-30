# A Google Workspace user was added to a group

ID: analytics/a-google-workspace-user-was-added-to-a-group
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A user added another user to a Google Workspace group.

## Goal

Adversaries may manipulate accounts and groups to maintain access to victim systems.

## Response

Check if the identity intended to perform this action, or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the user was added to a sensitive group. Follow further actions done by the account.
