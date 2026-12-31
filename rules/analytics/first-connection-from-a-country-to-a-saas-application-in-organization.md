# First connection from a country to a SaaS application in organization
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-connection-from-a-country-to-a-saas-application-in-organization

## Description

A user successfully connected to a SaaS application from an unusual country which was not observed in this organization before. This may indicate the account was compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variations (fields that differ from the rule above)

### First connection from a country to a SaaS application in organization via a suspicious IP
Sev: Low
