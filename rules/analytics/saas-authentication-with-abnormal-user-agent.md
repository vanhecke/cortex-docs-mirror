# SaaS authentication with abnormal user agent
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/saas-authentication-with-abnormal-user-agent

## Description

A user successfully authenticated to a SaaS application with an abnormal user agent.

## Attacker's goals

Use a legitimate user and authenticate via a SaaS service to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user has really moved to a new user agent app). Follow actions and suspicious activities regarding the user.

## Variations (fields that differ from the rule above)

### SaaS authentication with an offensive user agent
Sev: Low

**Description:**
A user successfully authenticated to a SaaS application with an offensive user agent.

### SaaS authentication with abnormal user agent via a suspicious IP
Sev: Low
