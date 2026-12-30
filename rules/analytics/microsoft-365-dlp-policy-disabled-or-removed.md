# Microsoft 365 DLP policy disabled or removed

ID: analytics/microsoft-365-dlp-policy-disabled-or-removed
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user disabled or removed a Microsoft 365 data loss prevention (DLP) policy, which may indicate DLP monitoring evasion.

## Goal

An attacker is attempting to bypass Microsoft 365 Data Loss Prevention (DLP) policies.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Monitor the user's activity for any access to sensitive data or data exfiltration. Investigate if any other security policies have been changed or removed.

## Variation 1: Rare Microsoft 365 DLP policy removal

Name: Rare Microsoft 365 DLP policy removal
Severity: Low
