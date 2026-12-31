# Exchange email-hiding transport rule
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Hide Artifacts: Email Hiding Rules (T1564.008)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-email-hiding-transport-rule

## Description

A user configured an Exchange transport rule that may be used to hide emails in the organization.

## Attacker's goals

Prevent an organization from warning users that they've been compromised (e.g. an internal spear-phishing campaign).

## Investigative actions

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the rule contains keywords and if they look suspicious. Investigate the IP address associated with the rule. Follow further actions done by the account. Check for a possible phishing campaign on the organization.* Look for multiple instances of email hiding, which may be an indication of a larger campaign.* Check if the user regularly configures transport rules.

## Variations (fields that differ from the rule above)

### Suspicious Exchange email-hiding transport rule
Sev: Medium

**Description:**
A user configured an Exchange transport rule that may be used to hide emails in the organization. The rule hides emails that contain suspicious keywords, which may be a sign of a compromised account.

### Exchange email-hiding transport rule based on message keywords
Sev: Low

**Description:**
A user configured an Exchange transport rule that may be used to hide emails in the organization. The rule hides emails that contain certain keywords, which may be a sign of a compromised account.
