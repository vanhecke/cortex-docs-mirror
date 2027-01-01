# Authentication to SaaS application with a first seen ASN in organization
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/authentication-to-saas-application-with-a-first-seen-asn-in-organization

## Description

An authentication to a SaaS application was made with a first seen ASN.

## Attacker's goals

[shared B0245]

## Investigative actions

Confirm that the activity is benign (e.g. the provider or location is allowed or a new user). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### Authentication to SaaS application with a first seen ASN in organization via a suspicious IP
Sev: Low
