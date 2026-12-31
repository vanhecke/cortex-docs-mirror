# Google Workspace user authentication information changed
Sev: Informational
Tactic: Credential Access (TA0006); Persistence (TA0003)
Tech: Modify Authentication Process: Multi-Factor Authentication (T1556.006); Account Manipulation (T1098)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/google-workspace-user-authentication-information-changed

## Description

Google Workspace authentication information was changed for a user.

## Attacker's goals

Adversaries may manipulate user authentication information to obtain Persistence or Bypass Multi-Factor Authentication (MFA) controls.

## Investigative actions

Verify if the authentication information change was authorized. Follow further actions done by the user and IP address.

## Variations (fields that differ from the rule above)

### Google Workspace administrative user authentication information changed
Sev: Low

### Google Workspace user authentication information changed by another account
Sev: Low
