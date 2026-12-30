# Gmail routing settings changed

ID: analytics/gmail-routing-settings-changed
Severity: Informational
Type: analytics_bioc
MITRE: Data Staged (T1074), Email Collection (T1114)
Tactics: Collection (TA0009)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

Gmail routing settings were modified.

## Goal

Email Collection.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new routing settings look suspicious. Investigate the IP address associated with the routing settings. Follow further actions done by the account.

## Variation 1: Gmail routing settings changed by a non-administrative Google Workspace identity

Name: Gmail routing settings changed by a non-administrative Google Workspace identity
Severity: Low
