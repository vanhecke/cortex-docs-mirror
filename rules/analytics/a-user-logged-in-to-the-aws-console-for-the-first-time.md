# A user logged in to the AWS console for the first time

ID: analytics/a-user-logged-in-to-the-aws-console-for-the-first-time
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Account Manipulation: Additional Cloud Credentials (T1098.001), Remote Services: Cloud Services (T1021.007)
Tactics: Initial Access (TA0001), Persistence (TA0003), Lateral Movement (TA0008)
Data sources: AWS Audit Log
Modules: Cloud

A user logged in to the AWS console for the first time.

## Goal

Evading detections by performing direct operations using the AWS console. Performing non-automatic operations easily.

## Response

Check if the identity is an AWS identity. Investigate which operations were performed by the identity.

## Variation 1: A non-user identity logged in to the AWS console for the first time

Name: A non-user identity logged in to the AWS console for the first time
Severity: Medium
Description: A non-user identity logged in to the AWS console for the first time.

## Variation 2: A user logged in to the AWS console for the first time with anomalous indicators

Name: A user logged in to the AWS console for the first time with anomalous indicators
Severity: Medium
