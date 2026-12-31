# Multiple risk indicators for a cloud identity
Sev: High
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-risk-indicators-for-a-cloud-identity

## Description

Multiple risk indicators detected for a cloud identity, combining unusual activity with activity from unusual geolocation or high-risk IP.

## Attacker's goals

Compromise a cloud user account to gain access and perform malicious activities.

## Investigative actions

Review the user's recent activity for any unauthorized actions. Rotate the user's credentials immediately if confirmed compromised.
