# An app was added to the Google Workspace trusted OAuth apps list

ID: analytics/an-app-was-added-to-the-google-workspace-trusted-oauth-apps-list
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556)
Tactics: Defense Impairment (TA0112)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace, Non-Human Identity Analytics

An identity added an OAuth app to the Google Workspace trusted OAuth apps list.

## Goal

Malicious OAuth apps can be used to request elevated permissions or to impersonate another user.

## Response

Check if the identity intended to perform this action, or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the app that was added to the trusted apps list looks suspicious. Follow further actions done by the account.

## Variation 1: An unusual app was added to the Google Workspace trusted OAuth apps list

Name: An unusual app was added to the Google Workspace trusted OAuth apps list
Severity: Low

## Variation 2: An app was added to the Google Workspace trusted OAuth apps list by a non-administrative identity

Name: An app was added to the Google Workspace trusted OAuth apps list by a non-administrative identity
Severity: Low
