# A user logged in at an unusual time via a SaaS application

ID: analytics/a-user-logged-in-at-an-unusual-time-via-a-saas-application
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Stealth (TA0005)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user connected via a SaaS application on a day and hour that is unusual for this user. This may indicate that the account was compromised.

## Goal

An attacker is attempting to evade detection.

## Response

Check the authentication of the user. Check further actions done by the account (e.g. creating files in suspicious locations, creating users, elevating permissions, etc.). Check if the user accessing remote resources or connecting to other services. Check if the user is logging in from an unusual time zone while traveling. Check if the user usually logs in from this country.

## Variation 1: A user logged in at an unusual time via a SaaS application via a suspicious IP

Name: A user logged in at an unusual time via a SaaS application via a suspicious IP
Severity: Low
