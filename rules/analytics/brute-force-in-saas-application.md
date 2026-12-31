# Brute Force in SaaS Application
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Brute Force (T1110); Brute Force: Password Guessing (T1110.001); Compromise Accounts: Cloud Accounts (T1586.003)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/brute-force-in-saas-application

## Description

An abnormally high amount of authentication attempts to a SaaS application were seen within a short period of time. This may have resulted from a brute-force attack.

## Attacker's goals

An attacker is attempting to gain access to an account secured with MFA.

## Investigative actions

Check the legitimacy of this activity and determine whether it is malicious or not. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variations (fields that differ from the rule above)

### Brute Force in SaaS Application on a Honey User Account
Sev: Medium

### Brute Force Threat Detected in SaaS Application
Sev: Medium

### Brute Force in SaaS Application with at least one IP tagged as a suspicious IP
Sev: Low
