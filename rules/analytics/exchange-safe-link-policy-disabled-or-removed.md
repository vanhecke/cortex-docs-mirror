# Exchange Safe Link policy disabled or removed

ID: analytics/exchange-safe-link-policy-disabled-or-removed
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Phishing: Spearphishing Link (T1566.002)
Tactics: Initial Access (TA0001), Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user disabled an Exchange Safe Link policy, which provides phishing protection to emails that contain hyperlinks.

## Goal

An attacker is attempting to bypass security measures associated with hyperlinks in email messages.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Look for email messages received with hyperlinks. Check for a possible phishing campaign on the organization.
