# Multiple risk indicators for a cloud identity

ID: analytics/multiple-risk-indicators-for-a-cloud-identity
Severity: High
Type: analytics
MITRE: Valid Accounts (T1078), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

Multiple risk indicators detected for a cloud identity, combining unusual activity with activity from unusual geolocation or high-risk IP.

## Goal

Compromise a cloud user account to gain access and perform malicious activities.

## Response

Review the user's recent activity for any unauthorized actions. Rotate the user's credentials immediately if confirmed compromised.
