# An app was removed from a blocked list in Google Workspace

ID: analytics/an-app-was-removed-from-a-blocked-list-in-google-workspace
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process (T1556)
Tactics: Defense Impairment (TA0112)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

An identity removed an app from Google Workspace blocked OAuth or third-party apps list.

## Goal

Malicious OAuth Apps can be used to request elevated permissions or to impersonate another user.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the app that was removed from the trusted apps list looks suspicious. Follow further actions done by the account.

## Variation 1: An app was removed from a blocked list in Google Workspace by a suspicious identity

Name: An app was removed from a blocked list in Google Workspace by a suspicious identity
Severity: Low

## Variation 2: An app was removed from a blocked list in Google Workspace by a non Google Workspace administrative user

Name: An app was removed from a blocked list in Google Workspace by a non Google Workspace administrative user
Severity: Low

## Variation 3: An app was removed from a blocked list in Google Workspace from an unusual ASN

Name: An app was removed from a blocked list in Google Workspace from an unusual ASN
Severity: Low
