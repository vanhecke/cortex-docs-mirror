# Slack DLP rule was deactivated

ID: analytics/slack-dlp-rule-was-deactivated
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Slack

A Data Loss Prevention (DLP) rule was deactivated in Slack.

## Goal

Adversaries may disable or modify DLP rules to impair defensive mechanisms, allowing exfiltration of sensitive data without triggering security controls.

## Response

Verify whether the DLP rule deactivation was authorized and performed for a business purpose. Review the user's recent activity in Slack for other suspicious administrative actions. Check if other DLP rules were also modified or deactivated around the same time. Investigate whether any sensitive data was shared after the DLP rule was removed. Correlate with sign-in events to verify the identity of the user performing the action.

## Variation 1: Slack DLP rule was deactivated with suspicious characteristics

Name: Slack DLP rule was deactivated with suspicious characteristics
Severity: Low
