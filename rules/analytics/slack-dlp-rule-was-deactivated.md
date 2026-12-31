# Slack DLP rule was deactivated
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/slack-dlp-rule-was-deactivated

## Description

A Data Loss Prevention (DLP) rule was deactivated in Slack.

## Attacker's goals

Adversaries may disable or modify DLP rules to impair defensive mechanisms, allowing exfiltration of sensitive data without triggering security controls.

## Investigative actions

Verify whether the DLP rule deactivation was authorized and performed for a business purpose. Review the user's recent activity in Slack for other suspicious administrative actions. Check if other DLP rules were also modified or deactivated around the same time. Investigate whether any sensitive data was shared after the DLP rule was removed. Correlate with sign-in events to verify the identity of the user performing the action.

## Variations (fields that differ from the rule above)

### Slack DLP rule was deactivated with suspicious characteristics
Sev: Low
