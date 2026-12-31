# A third-party application's access to the Google Workspace domain's resources was revoked
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-third-party-application-s-access-to-the-google-workspace-domain-s-resources-was-revoked

## Description

An identity removed a third-party application's access to Google Workspace domain's resources.

## Attacker's goals

An attacker might remove an application to impair the environment.

## Investigative actions

Check the Google Workspace Application settings to determine which actions were triggered. Investigate the source of the request and the user associated with it. Review the access control policies to determine if the removal of the application is allowed.
