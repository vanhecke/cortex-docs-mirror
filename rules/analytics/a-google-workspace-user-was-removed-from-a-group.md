# A Google Workspace user was removed from a group

ID: analytics/a-google-workspace-user-was-removed-from-a-group
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A user removed another user from a Google Workspace group.

## Goal

Adversaries may interrupt the availability of services and resources by inhibiting access to users.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the user's work can be affected by this action. Follow further actions done by the account.
