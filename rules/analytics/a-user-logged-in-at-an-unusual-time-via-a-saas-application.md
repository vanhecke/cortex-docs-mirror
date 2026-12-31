# A user logged in at an unusual time via a SaaS application
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/a-user-logged-in-at-an-unusual-time-via-a-saas-application

## Description

A user connected via a SaaS application on a day and hour that is unusual for this user. This may indicate that the account was compromised.

## Attacker's goals

An attacker is attempting to evade detection.

## Investigative actions

Check the authentication of the user. Check further actions done by the account (e.g. creating files in suspicious locations, creating users, elevating permissions, etc.). Check if the user accessing remote resources or connecting to other services. Check if the user is logging in from an unusual time zone while traveling. Check if the user usually logs in from this country.

## Variations (fields that differ from the rule above)

### A user logged in at an unusual time via a SaaS application via a suspicious IP
Sev: Low
