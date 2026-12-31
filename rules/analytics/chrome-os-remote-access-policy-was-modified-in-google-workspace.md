# Chrome OS Remote Access policy was modified in Google Workspace
Sev: Informational
Tactic: Lateral Movement (TA0008); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Remote Services (T1021)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/chrome-os-remote-access-policy-was-modified-in-google-workspace

## Description

A user modified Chrome OS Remote Access configuration in Google Workspace.

## Attacker's goals

Adversaries may modify remote access settings to maintain persistent access and bypass security controls.

## Investigative actions

Verify if the configuration change was authorized. Investigate the source IP address and account involved for malicious activity. Follow further actions performed by the account and Remote Access connections performed.

## Variations (fields that differ from the rule above)

### Suspicious Chrome OS Remote Access policy was modified in Google Workspace
Sev: Low

**Description:**
A user modified Chrome OS Remote Access configuration in Google Workspace. This is the first time the user performs this operation in the last 30 days.
