# External Sharing was turned on for Google Drive

ID: analytics/external-sharing-was-turned-on-for-google-drive
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

An identity has modified Google Drive sharing settings and allowed external sharing.

## Goal

Adversaries may exfiltrate data, such as sensitive documents.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). check the new setting details. Follow further actions done by the account.

## Variation 1: External Sharing was turned on for Google Drive by a non Google Workspace administrative user from an unusual ASN

Name: External Sharing was turned on for Google Drive by a non Google Workspace administrative user from an unusual ASN
Severity: Low

## Variation 2: External Sharing was turned on for Google Drive by a non Google Workspace administrative user

Name: External Sharing was turned on for Google Drive by a non Google Workspace administrative user
Severity: Low

## Variation 3: External Sharing was turned on for Google Drive from an unusual ASN

Name: External Sharing was turned on for Google Drive from an unusual ASN
Severity: Low
