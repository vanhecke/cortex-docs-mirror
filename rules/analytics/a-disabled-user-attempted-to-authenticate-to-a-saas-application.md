# A disabled user attempted to authenticate to a SaaS application

ID: analytics/a-disabled-user-attempted-to-authenticate-to-a-saas-application
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: OpenAI Audit, Salesforce, Slack Audit Log
Modules: Identity Threat Module

A disabled user attempted to authenticate to a SaaS application.

## Goal

Use an account that was possibly compromised in the past to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user returned from a long leave of absence). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variation 1: A disabled user attempted to authenticate to a SaaS application via a suspicious IP

Name: A disabled user attempted to authenticate to a SaaS application via a suspicious IP
Severity: Low
