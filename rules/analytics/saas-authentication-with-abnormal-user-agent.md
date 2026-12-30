# SaaS authentication with abnormal user agent

ID: analytics/saas-authentication-with-abnormal-user-agent
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user successfully authenticated to a SaaS application with an abnormal user agent.

## Goal

Use a legitimate user and authenticate via a SaaS service to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has really moved to a new user agent app). Follow actions and suspicious activities regarding the user.

## Variation 1: SaaS authentication with an offensive user agent

Name: SaaS authentication with an offensive user agent
Severity: Low
Description: A user successfully authenticated to a SaaS application with an offensive user agent.

## Variation 2: SaaS authentication with abnormal user agent via a suspicious IP

Name: SaaS authentication with abnormal user agent via a suspicious IP
Severity: Low
