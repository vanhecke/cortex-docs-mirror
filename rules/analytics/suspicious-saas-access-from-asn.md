# Suspicious SaaS access from ASN
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-saas-access-from-asn

## Description

A suspicious SaaS authentication was made by a user.

## Attacker's goals

[shared B0249]

## Investigative actions

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### Suspicious SaaS access from ASN via a suspicious IP
Sev: Low
