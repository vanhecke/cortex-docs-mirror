# Multiple failed logins from a single IP

ID: analytics/multiple-failed-logins-from-a-single-ip
Severity: Informational
Type: analytics
MITRE: Trusted Relationship (T1199), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

Multiple failed logins were observed in a short period of time from a single external IP. The IP is not a known identity provider.

## Goal

Gain initial access to the cloud console.

## Response

Check if the IP is a known IP. Check if a successful login from the same IP occurred after the failed login attempts.

## Variation 1: Multiple failed logins from an unknown IP

Name: Multiple failed logins from an unknown IP
Severity: Medium
Description: Multiple failed logins were observed in a short period of time from a single external IP. The IP is not a known identity provider. The IP is not a known IP in the organization. This could indicate on an active brute force attempt.

## Variation 2: Multiple failed logins from a single IP by a compromised AWS access key

Name: Multiple failed logins from a single IP by a compromised AWS access key
Severity: High
