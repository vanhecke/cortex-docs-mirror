# SaaS Password Spray

ID: analytics/saas-password-spray
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003), Brute Force: Password Guessing (T1110.001), Compromise Accounts: Cloud Accounts (T1586.003)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An abnormally high amount of SaaS authentication attempts were seen within a short period of time. This may have resulted from a login password spray attack.

## Goal

An attacker may be attempting to gain unauthorized access to user accounts.

## Response

See whether this was a legitimate action. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variation 1: SaaS Password Spray Involving a Honey User

Name: SaaS Password Spray Involving a Honey User
Severity: Medium

## Variation 2: SaaS Password Spray Threat Detected

Name: SaaS Password Spray Threat Detected
Severity: Medium

## Variation 3: SaaS Password Spray Activity Observed

Name: SaaS Password Spray Activity Observed
Severity: Low

## Variation 4: SaaS Password Spray via a suspicious IP

Name: SaaS Password Spray via a suspicious IP
Severity: Low
