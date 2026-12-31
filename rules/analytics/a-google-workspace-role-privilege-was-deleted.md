# A Google Workspace Role privilege was deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-google-workspace-role-privilege-was-deleted

## Description

A privilege was removed from a Google Workspace Role, This could potentially affect the access to services and data in the organization.

## Attacker's goals

Gain access to sensitive data stored in the workspace. Gain elevated privileges in the workspace.

## Investigative actions

Investigate who was assigned the deleted role privilege. Verify if the role privilege was deleted intentionally.
