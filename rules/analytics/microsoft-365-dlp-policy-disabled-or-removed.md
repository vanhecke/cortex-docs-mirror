# Microsoft 365 DLP policy disabled or removed
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-365-dlp-policy-disabled-or-removed

## Description

A user disabled or removed a Microsoft 365 data loss prevention (DLP) policy, which may indicate DLP monitoring evasion.

## Attacker's goals

An attacker is attempting to bypass Microsoft 365 Data Loss Prevention (DLP) policies.

## Investigative actions

Follow further actions done by the account. Verify that the configuration change was expected. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Monitor the user's activity for any access to sensitive data or data exfiltration. Investigate if any other security policies have been changed or removed.

## Variations (fields that differ from the rule above)

### Rare Microsoft 365 DLP policy removal
Sev: Low
