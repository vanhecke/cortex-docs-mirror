# An app was removed from a blocked list in Google Workspace
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process (T1556)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/an-app-was-removed-from-a-blocked-list-in-google-workspace

## Description

An identity removed an app from Google Workspace blocked OAuth or third-party apps list.

## Attacker's goals

Malicious OAuth Apps can be used to request elevated permissions or to impersonate another user.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the app that was removed from the trusted apps list looks suspicious. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### An app was removed from a blocked list in Google Workspace by a suspicious identity
Sev: Low

### An app was removed from a blocked list in Google Workspace by a non Google Workspace administrative user
Sev: Low

### An app was removed from a blocked list in Google Workspace from an unusual ASN
Sev: Low
