# Exchange mailbox audit bypass

ID: analytics/exchange-mailbox-audit-bypass
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user added mailbox audit bypass for an account. This will allow the account to perform actions without being logged, and may indicate an attempt to evade detection.

## Goal

An attacker may abuse the audit bypass mechanism to conceal actions and evade detection.

## Response

Follow further actions done by the account. Verify that the configuration change was expected.
