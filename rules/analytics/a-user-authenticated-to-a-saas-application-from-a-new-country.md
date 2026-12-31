# A user authenticated to a SaaS application from a new country
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-authenticated-to-a-saas-application-from-a-new-country

## Description

A user authenticated to a SaaS application from a country the user has not authenticated from before. This may indicate the account was compromised.

## Attacker's goals

Use an account that was possibly compromised to gain access to the SaaS application.

## Investigative actions

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN. Verify the country is approved for authenticating to the SaaS application. Follow further actions done by the user in the SaaS application.

## Variations (fields that differ from the rule above)

### A user authenticated to a SaaS application from a new country via a suspicious IP
Sev: Low
