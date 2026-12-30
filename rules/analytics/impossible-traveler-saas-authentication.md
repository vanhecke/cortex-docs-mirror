# Impossible traveler - SaaS authentication

ID: analytics/impossible-traveler-saas-authentication
Severity: Informational
Type: analytics
MITRE: Compromise Accounts: Cloud Accounts (T1586.003), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

User connected from several remote countries, at least one of which is not commonly used in the organization, within a short period of time. This may indicate the account is compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user routed their traffic via a VPN, or shared their credentials with a remote employee.

## Variation 1: Impossible traveler - SaaS authentication with at least one IP tagged as a suspicious IP

Name: Impossible traveler - SaaS authentication with at least one IP tagged as a suspicious IP
Severity: Low

## Variation 2: Possible Impossible traveler in SaaS application

Name: Possible Impossible traveler in SaaS application

## Variation 3: Native authentication impossible traveler from a VPN or proxy

Name: Native authentication impossible traveler from a VPN or proxy
