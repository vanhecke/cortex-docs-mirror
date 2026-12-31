# A Google Workspace identity performed an unusual admin console activity
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/a-google-workspace-identity-performed-an-unusual-admin-console-activity

## Description

A Google Workspace identity performed an admin console activity for the first time.

## Attacker's goals

To do.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the changes that were made look suspicious. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A non-administrative Google Workspace identity performed an unusual admin console activity
