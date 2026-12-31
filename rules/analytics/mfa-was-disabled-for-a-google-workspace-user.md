# MFA was disabled for a Google Workspace user
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Authentication Process: Multi-Factor Authentication (T1556.006)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mfa-was-disabled-for-a-google-workspace-user

## Description

Multi-Factor Authentication (MFA) has been disabled for a Google Workspace user.

## Attacker's goals

Adversaries may impair defenses by disabling Multi-Factor Authentication (MFA) to maintain persistence and evade detection.

## Investigative actions

Verify if the MFA disablement was authorized. Investigate the source IP and User Agent for previous malicious activity or anomalies. Follow further actions done by the user and IP address.

## Variations (fields that differ from the rule above)

### MFA was disabled for a Google Workspace administrative user
Sev: Medium

### MFA was disabled for a Google Workspace user by a different account for the first time
Sev: Low
