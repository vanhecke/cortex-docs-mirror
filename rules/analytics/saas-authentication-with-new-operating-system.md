# SaaS authentication with new operating system

ID: analytics/saas-authentication-with-new-operating-system
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user successfully authenticated via a SaaS application with a new operating system.

## Goal

Use a legitimate user and authenticate via a SaaS application to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.

## Variation 1: SaaS authentication with new operating system via a suspicious IP

Name: SaaS authentication with new operating system via a suspicious IP
Severity: Low
