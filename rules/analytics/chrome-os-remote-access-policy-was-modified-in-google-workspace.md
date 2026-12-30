# Chrome OS Remote Access policy was modified in Google Workspace

ID: analytics/chrome-os-remote-access-policy-was-modified-in-google-workspace
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Remote Services (T1021)
Tactics: Lateral Movement (TA0008), Defense Impairment (TA0112)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A user modified Chrome OS Remote Access configuration in Google Workspace.

## Goal

Adversaries may modify remote access settings to maintain persistent access and bypass security controls.

## Response

Verify if the configuration change was authorized. Investigate the source IP address and account involved for malicious activity. Follow further actions performed by the account and Remote Access connections performed.

## Variation 1: Suspicious Chrome OS Remote Access policy was modified in Google Workspace

Name: Suspicious Chrome OS Remote Access policy was modified in Google Workspace
Severity: Low
Description: A user modified Chrome OS Remote Access configuration in Google Workspace. This is the first time the user performs this operation in the last 30 days.
