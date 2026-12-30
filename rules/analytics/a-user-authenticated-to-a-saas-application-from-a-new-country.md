# A user authenticated to a SaaS application from a new country

ID: analytics/a-user-authenticated-to-a-saas-application-from-a-new-country
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user authenticated to a SaaS application from a country the user has not authenticated from before. This may indicate the account was compromised.

## Goal

Use an account that was possibly compromised to gain access to the SaaS application.

## Response

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN. Verify the country is approved for authenticating to the SaaS application. Follow further actions done by the user in the SaaS application.

## Variation 1: A user authenticated to a SaaS application from a new country via a suspicious IP

Name: A user authenticated to a SaaS application from a new country via a suspicious IP
Severity: Low
