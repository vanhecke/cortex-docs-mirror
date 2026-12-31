# Exchange Safe Link policy disabled or removed
Sev: Low
Tactic: Initial Access (TA0001); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Phishing: Spearphishing Link (T1566.002)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-safe-link-policy-disabled-or-removed

## Description

A user disabled an Exchange Safe Link policy, which provides phishing protection to emails that contain hyperlinks.

## Attacker's goals

An attacker is attempting to bypass security measures associated with hyperlinks in email messages.

## Investigative actions

Follow further actions done by the account. Verify that the configuration change was expected. Look for email messages received with hyperlinks. Check for a possible phishing campaign on the organization.
