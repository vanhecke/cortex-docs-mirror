# Impossible traveler - SaaS authentication
Sev: Informational
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts: Cloud Accounts (T1586.003); Brute Force: Password Guessing (T1110.001)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: 6 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/impossible-traveler-saas-authentication

## Description

User connected from several remote countries, at least one of which is not commonly used in the organization, within a short period of time. This may indicate the account is compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user routed their traffic via a VPN, or shared their credentials with a remote employee.

## Variations (fields that differ from the rule above)

### Impossible traveler - SaaS authentication with at least one IP tagged as a suspicious IP
Sev: Low

### Possible Impossible traveler in SaaS application

### Native authentication impossible traveler from a VPN or proxy
