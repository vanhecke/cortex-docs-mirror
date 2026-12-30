# Suspicious authentication to SaaS application with abnormal operating system

ID: analytics/suspicious-authentication-to-saas-application-with-abnormal-operating-system
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection

A user successfully authenticated to a SaaS application with an abnormal operating system.

## Goal

Use a legitimate user and authenticate to SaaS applications to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.

## Variation 1: Suspicious authentication to SaaS application with abnormal operating system via a suspicious IP

Name: Suspicious authentication to SaaS application with abnormal operating system via a suspicious IP
Severity: Low
