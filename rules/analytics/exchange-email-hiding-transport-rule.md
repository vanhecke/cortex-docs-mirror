# Exchange email-hiding transport rule

ID: analytics/exchange-email-hiding-transport-rule
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts: Email Hiding Rules (T1564.008)
Tactics: Stealth (TA0005)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user configured an Exchange transport rule that may be used to hide emails in the organization.

## Goal

Prevent an organization from warning users that they've been compromised (e.g. an internal spear-phishing campaign).

## Response

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the rule contains keywords and if they look suspicious. Investigate the IP address associated with the rule. Follow further actions done by the account. Check for a possible phishing campaign on the organization.* Look for multiple instances of email hiding, which may be an indication of a larger campaign.* Check if the user regularly configures transport rules.

## Variation 1: Suspicious Exchange email-hiding transport rule

Name: Suspicious Exchange email-hiding transport rule
Severity: Medium
Description: A user configured an Exchange transport rule that may be used to hide emails in the organization. The rule hides emails that contain suspicious keywords, which may be a sign of a compromised account.

## Variation 2: Exchange email-hiding transport rule based on message keywords

Name: Exchange email-hiding transport rule based on message keywords
Severity: Low
Description: A user configured an Exchange transport rule that may be used to hide emails in the organization. The rule hides emails that contain certain keywords, which may be a sign of a compromised account.
