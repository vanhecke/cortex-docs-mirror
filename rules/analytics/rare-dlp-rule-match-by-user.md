# Rare DLP rule match by user

ID: analytics/rare-dlp-rule-match-by-user
Severity: Informational
Type: analytics_bioc
MITRE: Data from Information Repositories: Sharepoint (T1213.002), Data from Information Repositories (T1213)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: O365 DLP Analytics

A user triggered an O365 DLP rule match, which may indicate an attacker's attempt to access sensitive information.

## Goal

An attacker is attempting to access sensitive information.

## Response

Review the details of the triggered DLP rule match. Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account. Communicate with the user to verify the legitimacy of the triggered event.

## Variation 1: DLP rule match by user for the first time

Name: DLP rule match by user for the first time
Severity: Low
