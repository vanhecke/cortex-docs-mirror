# AWS console login without MFA

ID: analytics/aws-console-login-without-mfa
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Account Manipulation: Additional Cloud Credentials (T1098.001), Multi-Factor Authentication Request Generation (T1621)
Tactics: Initial Access (TA0001), Persistence (TA0003), Credential Access (TA0006)
Data sources: AWS Audit Log
Modules: Cloud

An identity logged in to the AWS console without MFA.

## Goal

Bypassing multifactor authentication controls to gain unauthorized access to the cloud environment.

## Response

Determine why MFA was not enforced and whether MFA was ever enabled. Track any subsequent activity performed by the identity after the login to identify potential misuse.
