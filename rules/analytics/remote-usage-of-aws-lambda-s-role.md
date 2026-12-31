# Remote usage of AWS Lambda's role
Sev: Informational
Tactic: Credential Access (TA0006); Initial Access (TA0001)
Tech: Steal Application Access Token (T1528); Unsecured Credentials (T1552); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/remote-usage-of-aws-lambda-s-role

## Description

An AWS Lambda's role was used externally of the cloud environment.

## Attacker's goals

Exfiltrate token and abuse it remotely.

## Investigative actions

Check if the IAM role was assumed by an unknown identity. Check what API calls were executed using the access-key.

## Variations (fields that differ from the rule above)

### Remote command line usage of AWS Lambda's role
Sev: High

### Suspicious usage of AWS Lambda's role
Sev: Medium

### Suspicious usage of AWS Lambda's role
Sev: Low

### Suspicious usage of AWS Lambda's role
Sev: High

### Usage of AWS Lambda's role from a known ASN
