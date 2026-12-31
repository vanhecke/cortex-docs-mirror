# An Email address was added to AWS SES
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-email-address-was-added-to-aws-ses

## Description

An Email address was added to AWS SES.

## Attacker's goals

Gain access to SES account.* Abuse the new identity as a spambot.

## Investigative actions

Check which identity was added to the service.
