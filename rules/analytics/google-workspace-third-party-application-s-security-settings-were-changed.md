# Google Workspace third-party application's security settings were changed

ID: analytics/google-workspace-third-party-application-s-security-settings-were-changed
Severity: Informational
Type: analytics_bioc
MITRE: Domain or Tenant Policy Modification (T1484)
Tactics: Privilege Escalation (TA0004)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

An identity changed Google Workspace third-party application's security settings.

## Goal

Malicious apps can be used to access the organization's Google data.

## Response

Check if the identity intended to perform this action, or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new settings look suspicious. Follow further actions done by the account.

## Variation 1: Google Workspace third-party application's security settings were changed by a suspicious identity

Name: Google Workspace third-party application's security settings were changed by a suspicious identity
Severity: Low

## Variation 2: Google Workspace third-party application's security settings were changed from an unusual ASN

Name: Google Workspace third-party application's security settings were changed from an unusual ASN
Severity: Low

## Variation 3: Google Workspace third-party application's security settings were changed by a non Google Workspace administrative user

Name: Google Workspace third-party application's security settings were changed by a non Google Workspace administrative user
