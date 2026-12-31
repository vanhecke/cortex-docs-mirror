# Admin privileges were granted to a Google Workspace user
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/admin-privileges-were-granted-to-a-google-workspace-user

## Description

Admin privileges were granted to a Google Workspace user. This user now has access to additional administrative functions and settings.

## Attacker's goals

Gain access to sensitive data stored in Google Workspace. Manipulate or delete data stored in Google Workspace. Gain access to privileged features in Google Workspace.

## Investigative actions

Check which Google Workspace user was granted the admin privileges. Check if the user is authorized to be granted such privileges. Review the audit logs to determine the actions taken by the user.
