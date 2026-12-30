# Remote usage of AWS Lambda's role

ID: analytics/remote-usage-of-aws-lambda-s-role
Severity: Informational
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528), Unsecured Credentials (T1552), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Credential Access (TA0006), Initial Access (TA0001)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An AWS Lambda's role was used externally of the cloud environment.

## Goal

Exfiltrate token and abuse it remotely.

## Response

Check if the IAM role was assumed by an unknown identity. Check what API calls were executed using the access-key.

## Variation 1: Remote command line usage of AWS Lambda's role

Name: Remote command line usage of AWS Lambda's role
Severity: High

## Variation 2: Suspicious usage of AWS Lambda's role

Name: Suspicious usage of AWS Lambda's role
Severity: Medium

## Variation 3: Suspicious usage of AWS Lambda's role

Name: Suspicious usage of AWS Lambda's role
Severity: Low

## Variation 4: Suspicious usage of AWS Lambda's role

Name: Suspicious usage of AWS Lambda's role
Severity: High

## Variation 5: Usage of AWS Lambda's role from a known ASN

Name: Usage of AWS Lambda's role from a known ASN
