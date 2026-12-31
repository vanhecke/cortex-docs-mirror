# Suspicious authentication to SaaS application with abnormal operating system
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: OpenAI Audit; Salesforce; Slack Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-authentication-to-saas-application-with-abnormal-operating-system

## Description

A user successfully authenticated to a SaaS application with an abnormal operating system.

## Attacker's goals

Use a legitimate user and authenticate to SaaS applications to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.

## Variations (fields that differ from the rule above)

### Suspicious authentication to SaaS application with abnormal operating system via a suspicious IP
Sev: Low
