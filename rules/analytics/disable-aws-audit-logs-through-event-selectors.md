# Disable AWS audit logs through Event Selectors

ID: analytics/disable-aws-audit-logs-through-event-selectors
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

An AWS Cloudtrail Event Selector was modified. An attacker might use this technique to disable audit logs.

## Goal

Evade detection by filtering out audit logs.

## Response

Review the new event selector policy. Check The cloud identity activity prior/after to the event selectors policy modification.
