# Brute Force in SaaS Application

ID: analytics/brute-force-in-saas-application
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110), Brute Force: Password Guessing (T1110.001), Compromise Accounts: Cloud Accounts (T1586.003)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An abnormally high amount of authentication attempts to a SaaS application were seen within a short period of time. This may have resulted from a brute-force attack.

## Goal

An attacker is attempting to gain access to an account secured with MFA.

## Response

Check the legitimacy of this activity and determine whether it is malicious or not. Check if the user usually logs in from this country. Check whether a successful login was made after unsuccessful attempts.

## Variation 1: Brute Force in SaaS Application on a Honey User Account

Name: Brute Force in SaaS Application on a Honey User Account
Severity: Medium

## Variation 2: Brute Force Threat Detected in SaaS Application

Name: Brute Force Threat Detected in SaaS Application
Severity: Medium

## Variation 3: Brute Force in SaaS Application with at least one IP tagged as a suspicious IP

Name: Brute Force in SaaS Application with at least one IP tagged as a suspicious IP
Severity: Low
