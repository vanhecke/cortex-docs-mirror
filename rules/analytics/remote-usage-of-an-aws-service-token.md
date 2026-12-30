# Remote usage of an AWS service token

ID: analytics/remote-usage-of-an-aws-service-token
Severity: Low
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528), Use Alternate Authentication Material: Application Access Token (T1550.001), Unsecured Credentials (T1552), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Credential Access (TA0006), Lateral Movement (TA0008), Initial Access (TA0001)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An AWS service token was used externally of the cloud environment.

## Goal

Exfiltrate a token and abuse it remotely.

## Response

Check what actions were executed using the access-key. Check if the IAM role was assumed by a different identity.

## Variation 1: Suspicious usage of AWS service token

Name: Suspicious usage of AWS service token
Severity: Medium
