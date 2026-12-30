# Google Workspace user authentication information changed

ID: analytics/google-workspace-user-authentication-information-changed
Severity: Informational
Type: analytics_bioc
MITRE: Modify Authentication Process: Multi-Factor Authentication (T1556.006), Account Manipulation (T1098)
Tactics: Credential Access (TA0006), Persistence (TA0003)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

Google Workspace authentication information was changed for a user.

## Goal

Adversaries may manipulate user authentication information to obtain Persistence or Bypass Multi-Factor Authentication (MFA) controls.

## Response

Verify if the authentication information change was authorized. Follow further actions done by the user and IP address.

## Variation 1: Google Workspace administrative user authentication information changed

Name: Google Workspace administrative user authentication information changed
Severity: Low

## Variation 2: Google Workspace user authentication information changed by another account

Name: Google Workspace user authentication information changed by another account
Severity: Low
