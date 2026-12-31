# An app was added to the Google Workspace trusted OAuth apps list
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process (T1556)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/an-app-was-added-to-the-google-workspace-trusted-oauth-apps-list

## Description

An identity added an OAuth app to the Google Workspace trusted OAuth apps list.

## Attacker's goals

Malicious OAuth apps can be used to request elevated permissions or to impersonate another user.

## Investigative actions

Check if the identity intended to perform this action, or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the app that was added to the trusted apps list looks suspicious. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### An unusual app was added to the Google Workspace trusted OAuth apps list
Sev: Low

### An app was added to the Google Workspace trusted OAuth apps list by a non-administrative identity
Sev: Low
