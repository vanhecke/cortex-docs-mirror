# GCP service account impersonation attempt

ID: analytics/gcp-service-account-impersonation-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005), Trusted Relationship (T1199)
Tactics: Privilege Escalation (TA0004), Initial Access (TA0001)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An attempt to impersonate the GCP service account failed.

## Goal

Escalate privileges to gain elevated access to cloud resources.

## Response

Review activity on the target service account. Check which principals have permission to impersonate the service account.
