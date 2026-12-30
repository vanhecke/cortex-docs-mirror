# Slack DLP rule action applied

ID: analytics/slack-dlp-rule-action-applied
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Web Service (T1567)
Tactics: Exfiltration (TA0010)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

A Slack DLP rule action was triggered on a user's message.

## Goal

Adversaries or malicious insiders may attempt to exfiltrate sensitive data through Slack channels, triggering DLP rules designed to detect and prevent unauthorized data sharing.

## Response

Review the content that triggered the DLP rule to determine if sensitive data was being shared. Check the DLP action type to understand the enforcement action taken (e.g., alert only, block, tombstone). Investigate the channel where the DLP rule was triggered to assess the scope of potential data exposure. Review the user's recent activity in Slack for other DLP violations or suspicious behavior. Correlate with sign-in events to verify the identity of the user who triggered the DLP rule.

## Variation 1: Slack DLP rule action applied with suspicious characteristics

Name: Slack DLP rule action applied with suspicious characteristics
Severity: Low
