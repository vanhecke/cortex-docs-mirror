# Exchange email-hiding inbox rule
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts: Email Hiding Rules (T1564.008)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-email-hiding-inbox-rule

## Description

A user configured an Exchange inbox rule that may be used to hide emails.

## Attacker's goals

Prevent an organization from warning users that they've been compromised (e.g. an internal spear-phishing campaign).

## Investigative actions

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the rule. Review the rule keywords for suspicious or malicious terms. Follow further actions done by the account. Check for a possible phishing campaign on the organization. Look for multiple instances of email hiding, which may be an indication of a larger campaign. Check if the user regularly configures inbox rules.

## Variations (fields that differ from the rule above)

### Possible BEC Exchange email-hiding inbox rule
Sev: Medium

**Description:**
A user configured an Exchange inbox rule that may be used to hide emails. The rule contains characteristics that resemble a business email compromise (BEC) attack.

### Suspicious catch-all Exchange email-hiding inbox rule
Sev: Medium

**Description:**
A user configured an Exchange inbox rule that may be used to hide emails. The rule has no keywords or content filters, which means it hides all incoming emails.

### Suspicious Exchange email-hiding inbox rule
Sev: Medium

**Description:**
A user configured an Exchange inbox rule that may be used to hide emails. The rule hides emails that contain suspicious keywords, which may be a sign of a compromised account.

### Abnormal Exchange email-hiding inbox rule
Sev: Low
