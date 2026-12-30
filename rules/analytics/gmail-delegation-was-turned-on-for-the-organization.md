# Gmail delegation was turned on for the organization

ID: analytics/gmail-delegation-was-turned-on-for-the-organization
Severity: Informational
Type: analytics_bioc
MITRE: Domain or Tenant Policy Modification (T1484)
Tactics: Privilege Escalation (TA0004)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

A Google Workspace admin turned on Gmail delegation for all the organization's users.

## Goal

Email Collection.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if any user in the organization granted other users access to their mail inbox. Follow further actions done by the account.
