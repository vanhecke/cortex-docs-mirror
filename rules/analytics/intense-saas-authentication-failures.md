# Intense SaaS authentication failures

ID: analytics/intense-saas-authentication-failures
Severity: Informational
Type: analytics
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Brute Force: Password Spraying (T1110.003), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An abnormally high amount of SaaS authentication attempts were seen within a short period of time. This could be the outcome of a brute-force login attempt.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Check the legitimacy of this activity and determine whether it is malicious or not. Check whether a successful login was made after unsuccessful attempts.

## Variation 1: Intense SaaS authentication failures via a suspicious IP

Name: Intense SaaS authentication failures via a suspicious IP
Severity: Low
