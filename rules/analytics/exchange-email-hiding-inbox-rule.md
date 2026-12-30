# Exchange email-hiding inbox rule

ID: analytics/exchange-email-hiding-inbox-rule
Severity: Informational
Type: analytics_bioc
MITRE: Hide Artifacts: Email Hiding Rules (T1564.008)
Tactics: Stealth (TA0005)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user configured an Exchange inbox rule that may be used to hide emails.

## Goal

Prevent an organization from warning users that they've been compromised (e.g. an internal spear-phishing campaign).

## Response

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the rule. Review the rule keywords for suspicious or malicious terms. Follow further actions done by the account. Check for a possible phishing campaign on the organization. Look for multiple instances of email hiding, which may be an indication of a larger campaign. Check if the user regularly configures inbox rules.

## Variation 1: Possible BEC Exchange email-hiding inbox rule

Name: Possible BEC Exchange email-hiding inbox rule
Severity: Medium
Description: A user configured an Exchange inbox rule that may be used to hide emails. The rule contains characteristics that resemble a business email compromise (BEC) attack.

## Variation 2: Suspicious catch-all Exchange email-hiding inbox rule

Name: Suspicious catch-all Exchange email-hiding inbox rule
Severity: Medium
Description: A user configured an Exchange inbox rule that may be used to hide emails. The rule has no keywords or content filters, which means it hides all incoming emails.

## Variation 3: Suspicious Exchange email-hiding inbox rule

Name: Suspicious Exchange email-hiding inbox rule
Severity: Medium
Description: A user configured an Exchange inbox rule that may be used to hide emails. The rule hides emails that contain suspicious keywords, which may be a sign of a compromised account.

## Variation 4: Abnormal Exchange email-hiding inbox rule

Name: Abnormal Exchange email-hiding inbox rule
Severity: Low
