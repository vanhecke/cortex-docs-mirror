# AWS console login without MFA
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003); Credential Access (TA0006)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Account Manipulation: Additional Cloud Credentials (T1098.001); Multi-Factor Authentication Request Generation (T1621)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-console-login-without-mfa

## Description

An identity logged in to the AWS console without MFA.

## Attacker's goals

Bypassing multifactor authentication controls to gain unauthorized access to the cloud environment.

## Investigative actions

Determine why MFA was not enforced and whether MFA was ever enabled. Track any subsequent activity performed by the identity after the login to identify potential misuse.
