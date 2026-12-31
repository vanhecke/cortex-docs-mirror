# Slack DLP rule action applied
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Web Service (T1567)
ReqData: Slack Audit Log
DetMods: Identity Threat Module
Tags: Slack
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/slack-dlp-rule-action-applied

## Description

A Slack DLP rule action was triggered on a user's message.

## Attacker's goals

Adversaries or malicious insiders may attempt to exfiltrate sensitive data through Slack channels, triggering DLP rules designed to detect and prevent unauthorized data sharing.

## Investigative actions

Review the content that triggered the DLP rule to determine if sensitive data was being shared. Check the DLP action type to understand the enforcement action taken (e.g., alert only, block, tombstone). Investigate the channel where the DLP rule was triggered to assess the scope of potential data exposure. Review the user's recent activity in Slack for other DLP violations or suspicious behavior. Correlate with sign-in events to verify the identity of the user who triggered the DLP rule.

## Variations (fields that differ from the rule above)

### Slack DLP rule action applied with suspicious characteristics
Sev: Low
