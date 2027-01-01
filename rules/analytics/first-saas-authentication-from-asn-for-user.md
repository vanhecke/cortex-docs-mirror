# First SaaS authentication from ASN for user
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-saas-authentication-from-asn-for-user

## Description

A user successfully authenticated via a SaaS application with a new ASN.

## Attacker's goals

[shared B0245]

## Investigative actions

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### First SaaS authentication from ASN for user via a suspicious IP
Sev: Low
