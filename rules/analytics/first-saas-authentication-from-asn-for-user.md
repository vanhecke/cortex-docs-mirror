# First SaaS authentication from ASN for user

ID: analytics/first-saas-authentication-from-asn-for-user
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user successfully authenticated via a SaaS application with a new ASN.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variation 1: First SaaS authentication from ASN for user via a suspicious IP

Name: First SaaS authentication from ASN for user via a suspicious IP
Severity: Low
