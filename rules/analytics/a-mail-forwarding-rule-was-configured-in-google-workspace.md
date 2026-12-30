# A mail forwarding rule was configured in Google Workspace

ID: analytics/a-mail-forwarding-rule-was-configured-in-google-workspace
Severity: Medium
Type: analytics_bioc
MITRE: Email Collection: Email Forwarding Rule (T1114.003), Automated Exfiltration (T1020), Email Collection (T1114)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

A rule was set up to forward emails outside the Google Workspace domain.

## Goal

Adversaries may abuse email forwarding rules to monitor the activities of a victim, steal information, and further gain intelligence on the victim or the victim's organization to use as part of further exploits or operations. Furthermore, email forwarding rules can allow adversaries to maintain persistent access to victim's emails even after compromised credentials are reset by administrators.

## Response

Check if the identity intended to preform this action, * and look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the forwarding domain is an unknown external domain and look up its reputation. Follow further actions done by the account.

## Variation 1: A mail forwarding rule was configured in Google Workspace to an uncommon domain

Name: A mail forwarding rule was configured in Google Workspace to an uncommon domain
Severity: High
