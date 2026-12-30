# Exchange Safe Attachment policy disabled or removed

ID: analytics/exchange-safe-attachment-policy-disabled-or-removed
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Phishing: Spearphishing Attachment (T1566.001)
Tactics: Initial Access (TA0001), Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user disabled an Exchange Safe Attachment policy, which provides phishing protection to email attachments.

## Goal

An attacker may attempt to disable the Safe Attachment policy to evade detection.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Check for a possible phishing campaign on the organization.
