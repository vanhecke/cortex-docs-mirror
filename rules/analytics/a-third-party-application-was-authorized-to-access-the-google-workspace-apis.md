# A third-party application was authorized to access the Google Workspace APIs
Sev: Informational
Tactic: Initial Access (TA0001); Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-third-party-application-was-authorized-to-access-the-google-workspace-apis

## Description

A domain administrator authorized a third-party application to access the Google Workspace APIs. This allows the application to interact with the domain user's data within the authorized scope, as specified in the API call.

## Attacker's goals

Gain access to Google Workspace data and services. Collect confidential information from Google Workspace. Compromise user accounts and data.

## Investigative actions

Check which account was granted access to the Domain API. Identify the source IP address of the request. Verify the legitimacy of the request.
