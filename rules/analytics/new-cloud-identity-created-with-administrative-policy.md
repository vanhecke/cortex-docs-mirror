# New cloud identity created with administrative policy

ID: analytics/new-cloud-identity-created-with-administrative-policy
Severity: Low
Type: analytics
MITRE: Create Account: Cloud Account (T1136.003), Create Account (T1136), Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

New cloud identity was created and assigned administrative policy.

## Goal

Escalate privileges in cloud environments.

## Response

Confirm whether this activity was intentional. Check for other API calls that were executed by the identity. Look for any suspicious behavior from the IAM user/role to whom the administrative policy was attached.

## Variation 1: Administrative IAM User Created with Credentials

Name: Administrative IAM User Created with Credentials
Goal: Escalate privileges in cloud environments. Maintain persistence in cloud environments.
Response: Confirm whether this activity was intentional. Check for other API calls that were executed by the identity. Look for any suspicious behavior from the IAM user/role to whom the administrative policy was attached. Examine what additional API calls were made by the identity or by the newly created access token.
