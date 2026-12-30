# First connection from a country to a SaaS application in organization

ID: analytics/first-connection-from-a-country-to-a-saas-application-in-organization
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user successfully connected to a SaaS application from an unusual country which was not observed in this organization before. This may indicate the account was compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variation 1: First connection from a country to a SaaS application in organization via a suspicious IP

Name: First connection from a country to a SaaS application in organization via a suspicious IP
Severity: Low
