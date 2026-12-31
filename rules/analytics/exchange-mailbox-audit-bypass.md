# Exchange mailbox audit bypass
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-mailbox-audit-bypass

## Description

A user added mailbox audit bypass for an account. This will allow the account to perform actions without being logged, and may indicate an attempt to evade detection.

## Attacker's goals

An attacker may abuse the audit bypass mechanism to conceal actions and evade detection.

## Investigative actions

Follow further actions done by the account. Verify that the configuration change was expected.
