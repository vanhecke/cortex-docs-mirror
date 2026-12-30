# A third-party application's access to the Google Workspace domain's resources was revoked

ID: analytics/a-third-party-application-s-access-to-the-google-workspace-domain-s-resources-was-revoked
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

An identity removed a third-party application's access to Google Workspace domain's resources.

## Goal

An attacker might remove an application to impair the environment.

## Response

Check the Google Workspace Application settings to determine which actions were triggered. Investigate the source of the request and the user associated with it. Review the access control policies to determine if the removal of the application is allowed.
