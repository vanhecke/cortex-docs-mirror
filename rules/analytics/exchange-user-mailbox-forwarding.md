# Exchange user mailbox forwarding

ID: analytics/exchange-user-mailbox-forwarding
Severity: Low
Type: analytics_bioc
MITRE: Email Collection: Email Forwarding Rule (T1114.003), Automated Exfiltration (T1020), Email Collection (T1114)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user configured Exchange SMTP forwarding on a mailbox, which forwards all emails sent to that mailbox to a specified recipient.

## Goal

Leverage a compromised user account to modify a mailbox's settings to forward emails to an external recipient and collect sensitive information.

## Response

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the forwarding domain is an unknown external domain. Investigate the IP address associated with the rule. Follow further actions done by the account.

## Variation 1: Exchange user mailbox forwarding by a delegate user

Name: Exchange user mailbox forwarding by a delegate user
Severity: Informational
Description: A user configured Exchange SMTP forwarding on a mailbox, which forwards all emails sent to that mailbox to a specified recipient. The user who set the forwarding is a delegated user, who performed this action on behalf of another user.

## Variation 2: Suspicious Exchange user mailbox forwarding

Name: Suspicious Exchange user mailbox forwarding
Severity: Medium
