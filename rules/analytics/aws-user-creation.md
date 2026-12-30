# AWS user creation

ID: analytics/aws-user-creation
Severity: Informational
Type: analytics_bioc
MITRE: Create Account: Cloud Account (T1136.003)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An AWS user creation was attempted.

## Goal

Maintaining persistence by creating backdoor users or malicious resources, ensuring ongoing access even if their initial entry is detected.

## Response

Check which user was created. Investigate the created user role and permissions. Verify the user who created the new identity is aware of this action. Review the recent history of IAM user creation performed by {identity_name} — a spike may indicate scripted persistence. Determine the typical role of {identity_name} (e.g., IT/DevOps) and whether user creation is expected for this identity. Be aware of any suspicious activity originating from the new user.

## Variation 1: AWS user creation from an unfamiliar IP address

Name: AWS user creation from an unfamiliar IP address
Severity: Low
