# MFA was disabled for a Google Workspace user

ID: analytics/mfa-was-disabled-for-a-google-workspace-user
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process: Multi-Factor Authentication (T1556.006)
Tactics: Defense Impairment (TA0112)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

Multi-Factor Authentication (MFA) has been disabled for a Google Workspace user.

## Goal

Adversaries may impair defenses by disabling Multi-Factor Authentication (MFA) to maintain persistence and evade detection.

## Response

Verify if the MFA disablement was authorized. Investigate the source IP and User Agent for previous malicious activity or anomalies. Follow further actions done by the user and IP address.

## Variation 1: MFA was disabled for a Google Workspace administrative user

Name: MFA was disabled for a Google Workspace administrative user
Severity: Medium

## Variation 2: MFA was disabled for a Google Workspace user by a different account for the first time

Name: MFA was disabled for a Google Workspace user by a different account for the first time
Severity: Low
