# GCP service account impersonation attempt
Sev: Informational
Tactic: Privilege Escalation (TA0004); Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005); Trusted Relationship (T1199)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-service-account-impersonation-attempt

## Description

An attempt to impersonate the GCP service account failed.

## Attacker's goals

Escalate privileges to gain elevated access to cloud resources.

## Investigative actions

Review activity on the target service account. Check which principals have permission to impersonate the service account.
