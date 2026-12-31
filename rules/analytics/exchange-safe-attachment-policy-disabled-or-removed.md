# Exchange Safe Attachment policy disabled or removed
Sev: Low
Tactic: Initial Access (TA0001); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Phishing: Spearphishing Attachment (T1566.001)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-safe-attachment-policy-disabled-or-removed

## Description

A user disabled an Exchange Safe Attachment policy, which provides phishing protection to email attachments.

## Attacker's goals

An attacker may attempt to disable the Safe Attachment policy to evade detection.

## Investigative actions

Follow further actions done by the account. Verify that the configuration change was expected. Check for a possible phishing campaign on the organization.
