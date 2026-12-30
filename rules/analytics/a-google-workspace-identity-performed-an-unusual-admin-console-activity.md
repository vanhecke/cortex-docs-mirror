# A Google Workspace identity performed an unusual admin console activity

ID: analytics/a-google-workspace-identity-performed-an-unusual-admin-console-activity
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A Google Workspace identity performed an admin console activity for the first time.

## Goal

To do.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the changes that were made look suspicious. Follow further actions done by the account.

## Variation 1: A non-administrative Google Workspace identity performed an unusual admin console activity

Name: A non-administrative Google Workspace identity performed an unusual admin console activity
