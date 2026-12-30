# An app was added to Google Marketplace

ID: analytics/an-app-was-added-to-google-marketplace
Severity: Informational
Type: analytics_bioc
MITRE: Remote Access Tools (T1219)
Tactics: Command and Control (TA0011)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

An app was added to the Google Workspace Marketplace.

## Goal

An adversary may add a malicious application to an organization's Google Workspace domain to maintain a presence in their target's organization and steal data.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate the new app that was added to Google workspace Marketplace. Follow further actions done by the account.

## Variation 1: An app was added to Google Marketplace by a non-administrative identity

Name: An app was added to Google Marketplace by a non-administrative identity

## Variation 2: An app was added to Google Marketplace from an unusual ASN

Name: An app was added to Google Marketplace from an unusual ASN
Severity: Low

## Variation 3: An unusual app was added to Google Marketplace

Name: An unusual app was added to Google Marketplace
Severity: Low
