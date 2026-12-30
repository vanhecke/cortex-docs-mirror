# IP Rotation Pattern in Password Spray on a SaaS Application

ID: analytics/ip-rotation-pattern-in-password-spray-on-a-saas-application
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003), Brute Force: Password Guessing (T1110.001), Compromise Accounts: Cloud Accounts (T1586.003)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A high volume of authentication attempts to a SaaS application was observed in a short time window. This behavior may indicate a password spray attack targeting multiple accounts.

## Goal

An attacker may be attempting to compromise user accounts through unauthorized access attempts.

## Response

Determine if the activity was performed by a legitimate user. Check for any successful logins that occurred following a series of failed attempts. Investigate the AS organization and evaluate the ASN's reputation for malicious activity. Review historical login behavior from the same IP addresses or ASN. Validate whether MFA was triggered or bypassed during the authentication attempts.

## Variation 1: Potential Targeted Password Spray on a SaaS application Activity Detected

Name: Potential Targeted Password Spray on a SaaS application Activity Detected
Severity: Medium

## Variation 2: Suspicious Login Attempts to a SaaS application from Multiple IPs

Name: Suspicious Login Attempts to a SaaS application from Multiple IPs
Severity: Low

## Variation 3: IP Rotation Pattern in Password Spray on a SaaS Application with at least one IP tagged as a suspicious IP

Name: IP Rotation Pattern in Password Spray on a SaaS Application with at least one IP tagged as a suspicious IP
Severity: Low
