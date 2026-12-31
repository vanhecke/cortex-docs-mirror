# External Sharing was turned on for Google Drive
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/external-sharing-was-turned-on-for-google-drive

## Description

An identity has modified Google Drive sharing settings and allowed external sharing.

## Attacker's goals

Adversaries may exfiltrate data, such as sensitive documents.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). check the new setting details. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### External Sharing was turned on for Google Drive by a non Google Workspace administrative user from an unusual ASN
Sev: Low

### External Sharing was turned on for Google Drive by a non Google Workspace administrative user
Sev: Low

### External Sharing was turned on for Google Drive from an unusual ASN
Sev: Low
