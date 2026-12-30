# A third-party application was authorized to access the Google Workspace APIs

ID: analytics/a-third-party-application-was-authorized-to-access-the-google-workspace-apis
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Privilege Escalation (TA0004)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

A domain administrator authorized a third-party application to access the Google Workspace APIs. This allows the application to interact with the domain user's data within the authorized scope, as specified in the API call.

## Goal

Gain access to Google Workspace data and services. Collect confidential information from Google Workspace. Compromise user accounts and data.

## Response

Check which account was granted access to the Domain API. Identify the source IP address of the request. Verify the legitimacy of the request.
