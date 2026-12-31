# A disabled user attempted to authenticate to a SaaS application
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-disabled-user-attempted-to-authenticate-to-a-saas-application

## Description

A disabled user attempted to authenticate to a SaaS application.

## Attacker's goals

Use an account that was possibly compromised in the past to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user returned from a long leave of absence). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variations (fields that differ from the rule above)

### A disabled user attempted to authenticate to a SaaS application via a suspicious IP
Sev: Low
