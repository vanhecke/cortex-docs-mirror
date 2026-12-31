# IP Rotation Pattern in Password Spray on a SaaS Application
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Brute Force: Password Spraying (T1110.003); Brute Force: Password Guessing (T1110.001); Compromise Accounts: Cloud Accounts (T1586.003)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ip-rotation-pattern-in-password-spray-on-a-saas-application

## Description

A high volume of authentication attempts to a SaaS application was observed in a short time window. This behavior may indicate a password spray attack targeting multiple accounts.

## Attacker's goals

An attacker may be attempting to compromise user accounts through unauthorized access attempts.

## Investigative actions

Determine if the activity was performed by a legitimate user. Check for any successful logins that occurred following a series of failed attempts. Investigate the AS organization and evaluate the ASN's reputation for malicious activity. Review historical login behavior from the same IP addresses or ASN. Validate whether MFA was triggered or bypassed during the authentication attempts.

## Variations (fields that differ from the rule above)

### Potential Targeted Password Spray on a SaaS application Activity Detected
Sev: Medium

### Suspicious Login Attempts to a SaaS application from Multiple IPs
Sev: Low

### IP Rotation Pattern in Password Spray on a SaaS Application with at least one IP tagged as a suspicious IP
Sev: Low
