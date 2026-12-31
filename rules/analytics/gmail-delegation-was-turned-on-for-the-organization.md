# Gmail delegation was turned on for the organization
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Domain or Tenant Policy Modification (T1484)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gmail-delegation-was-turned-on-for-the-organization

## Description

A Google Workspace admin turned on Gmail delegation for all the organization's users.

## Attacker's goals

Email Collection.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if any user in the organization granted other users access to their mail inbox. Follow further actions done by the account.
