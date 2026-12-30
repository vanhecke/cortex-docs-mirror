# Unusual IAM enumeration activity by a non-user Identity

ID: analytics/unusual-iam-enumeration-activity-by-a-non-user-identity
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery (T1087), Permission Groups Discovery (T1069), Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: Gcp Audit Log
Modules: Cloud

An unusual command which may be related to an IAM recon enumeration was executed by a non-user identity.

## Goal

Collect information on the cloud environment, including IAM users, groups, roles, and policies.

## Response

Check if the API call was made by the identity. Check if there are additional unusual API calls from the identity.
