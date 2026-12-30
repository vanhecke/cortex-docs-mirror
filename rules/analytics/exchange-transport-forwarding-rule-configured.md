# Exchange transport forwarding rule configured

ID: analytics/exchange-transport-forwarding-rule-configured
Severity: Low
Type: analytics_bioc
MITRE: Email Collection: Email Forwarding Rule (T1114.003), Automated Exfiltration (T1020), Email Collection (T1114)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user configured an Exchange transport (mail flow) forwarding rule, which is applied to all emails that match certain conditions in the organization.

## Goal

Forward all emails in the organization that match specific criteria to an external recipient to collect sensitive information.

## Response

Check what mailboxes are affected by the transport rule. Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the forwarding domain is an unknown external domain and look up its reputation. Investigate the IP address associated with the rule. Follow further actions done by the account. Check for a possible phishing campaign on the organization. Look for emails sent to this recipient by other users.

## Variation 1: Exchange transport forwarding rule configured by a delegate user

Name: Exchange transport forwarding rule configured by a delegate user
Severity: Informational
Description: A user configured an Exchange transport (mail flow) forwarding rule, which is applied to all emails that match certain conditions in the organization. The user who set the forwarding is a delegated user, who performed this action on behalf of another user.

## Variation 2: Suspicious Exchange transport forwarding rule configured

Name: Suspicious Exchange transport forwarding rule configured
Severity: Medium
