# Intense SaaS authentication failures
Sev: Informational
Tactic: Credential Access (TA0006); Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Brute Force: Password Spraying (T1110.003); Brute Force: Password Guessing (T1110.001)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/intense-saas-authentication-failures

## Description

An abnormally high amount of SaaS authentication attempts were seen within a short period of time. This could be the outcome of a brute-force login attempt.

## Attacker's goals

An attacker is attempting to gain access to an account secured with MFA.

## Investigative actions

Check the legitimacy of this activity and determine whether it is malicious or not. Check whether a successful login was made after unsuccessful attempts.

## Variations (fields that differ from the rule above)

### Intense SaaS authentication failures via a suspicious IP
Sev: Low
