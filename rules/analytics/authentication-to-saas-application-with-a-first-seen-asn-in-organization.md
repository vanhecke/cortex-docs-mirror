# Authentication to SaaS application with a first seen ASN in organization

ID: analytics/authentication-to-saas-application-with-a-first-seen-asn-in-organization
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

An authentication to a SaaS application was made with a first seen ASN.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the provider or location is allowed or a new user). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variation 1: Authentication to SaaS application with a first seen ASN in organization via a suspicious IP

Name: Authentication to SaaS application with a first seen ASN in organization via a suspicious IP
Severity: Low
