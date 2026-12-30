# A Google Workspace Role privilege was deleted

ID: analytics/a-google-workspace-role-privilege-was-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A privilege was removed from a Google Workspace Role, This could potentially affect the access to services and data in the organization.

## Goal

Gain access to sensitive data stored in the workspace. Gain elevated privileges in the workspace.

## Response

Investigate who was assigned the deleted role privilege. Verify if the role privilege was deleted intentionally.
