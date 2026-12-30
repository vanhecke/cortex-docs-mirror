# Suspicious SaaS access from ASN

ID: analytics/suspicious-saas-access-from-asn
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A suspicious SaaS authentication was made by a user.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variation 1: Suspicious SaaS access from ASN via a suspicious IP

Name: Suspicious SaaS access from ASN via a suspicious IP
Severity: Low
