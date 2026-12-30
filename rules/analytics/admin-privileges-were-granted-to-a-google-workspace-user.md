# Admin privileges were granted to a Google Workspace user

ID: analytics/admin-privileges-were-granted-to-a-google-workspace-user
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

Admin privileges were granted to a Google Workspace user. This user now has access to additional administrative functions and settings.

## Goal

Gain access to sensitive data stored in Google Workspace. Manipulate or delete data stored in Google Workspace. Gain access to privileged features in Google Workspace.

## Response

Check which Google Workspace user was granted the admin privileges. Check if the user is authorized to be granted such privileges. Review the audit logs to determine the actions taken by the user.
