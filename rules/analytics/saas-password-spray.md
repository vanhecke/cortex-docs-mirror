# SaaS Password Spray
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Brute Force: Password Spraying (T1110.003); Brute Force: Password Guessing (T1110.001); Compromise Accounts: Cloud Accounts (T1586.003)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/saas-password-spray

## Description

An abnormally high amount of SaaS authentication attempts were seen within a short period of time. This may have resulted from a login password spray attack.

## Attacker's goals

An attacker may be attempting to gain unauthorized access to user accounts.

## Investigative actions

See whether this was a legitimate action. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variations (fields that differ from the rule above)

### SaaS Password Spray Involving a Honey User
Sev: Medium

### SaaS Password Spray Threat Detected
Sev: Medium

### SaaS Password Spray Activity Observed
Sev: Low

### SaaS Password Spray via a suspicious IP
Sev: Low
