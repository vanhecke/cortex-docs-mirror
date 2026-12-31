# Unusual IAM enumeration activity by a non-user Identity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087); Permission Groups Discovery (T1069); Cloud Service Discovery (T1526)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-iam-enumeration-activity-by-a-non-user-identity

## Description

An unusual command which may be related to an IAM recon enumeration was executed by a non-user identity.

## Attacker's goals

Collect information on the cloud environment, including IAM users, groups, roles, and policies.

## Investigative actions

Check if the API call was made by the identity. Check if there are additional unusual API calls from the identity.
