# Exchange inbox forwarding rule configured

ID: analytics/exchange-inbox-forwarding-rule-configured
Severity: Informational
Type: analytics_bioc
MITRE: Email Collection: Email Forwarding Rule (T1114.003), Automated Exfiltration (T1020), Email Collection (T1114)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user configured an Exchange inbox forwarding rule, which forwards emails that meet specific conditions.

## Goal

Create an inbox rule using a compromised user account to automatically forward emails containing specific conditions to an external recipient.

## Response

Check what conditions are met in the inbox rule (e.g. specific keywords in the subject or body). Determine if any of the conditions and keywords look suspicious. Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the forwarding domain is an unknown external domain and look up its reputation. Investigate the IP address associated with the rule. Follow further actions done by the account. Check for a possible phishing campaign on the organization. Look for emails sent to this recipient by other users.

## Variation 1: Exchange inbox forwarding rule configured by a delegate user

Name: Exchange inbox forwarding rule configured by a delegate user
Description: A user configured an Exchange inbox forwarding rule, which forwards emails that meet specific conditions. The user who set the forwarding is a delegated user, who performed this action on behalf of another user.

## Variation 2: Suspicious Exchange inbox forwarding rule configured

Name: Suspicious Exchange inbox forwarding rule configured
Severity: Medium

## Variation 3: External Exchange inbox forwarding rule configured

Name: External Exchange inbox forwarding rule configured
Severity: Low
Description: A user configured an Exchange inbox forwarding rule, which forwards emails that meet specific conditions. The rule forwards emails to a public domain, which may be a sign of compromise.
