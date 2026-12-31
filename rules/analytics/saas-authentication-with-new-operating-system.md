# SaaS authentication with new operating system
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/saas-authentication-with-new-operating-system

## Description

A user successfully authenticated via a SaaS application with a new operating system.

## Attacker's goals

Use a legitimate user and authenticate via a SaaS application to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.

## Variations (fields that differ from the rule above)

### SaaS authentication with new operating system via a suspicious IP
Sev: Low
