# Okta account unlock

ID: analytics/okta-account-unlock
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

Okta user account was unlocked.

## Goal

The attacker's goal is to gain unauthorized access to sensitive information or resources and to gain control over the locked account.

## Response

Monitor the user account for indications of compromise, such as irregular login patterns or atypical activities. Examine the user's actions preceding and following the activation of the alert. Initiate contact with the user to verify the authenticity of the account unlock action. Check account the user successfully authenticated after the event. Continue monitoring the account for any subsequent actions that may indicate suspicious behavior.

## Variation 1: Okta account unlock with suspicious characteristics

Name: Okta account unlock with suspicious characteristics
Severity: Low
