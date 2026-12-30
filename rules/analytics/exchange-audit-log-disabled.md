# Exchange audit log disabled

ID: analytics/exchange-audit-log-disabled
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user disabled the Exchange audit log. This may indicate an attempt to evade detection.

## Goal

An attacker is attempting to evade detection.

## Response

Follow further actions done by the account. Verify that the configuration change was expected. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).
