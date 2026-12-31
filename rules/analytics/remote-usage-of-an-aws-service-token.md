# Remote usage of an AWS service token
Sev: Low
Tactic: Credential Access (TA0006); Lateral Movement (TA0008); Initial Access (TA0001)
Tech: Steal Application Access Token (T1528); Use Alternate Authentication Material: Application Access Token (T1550.001); Unsecured Credentials (T1552); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/remote-usage-of-an-aws-service-token

## Description

An AWS service token was used externally of the cloud environment.

## Attacker's goals

Exfiltrate a token and abuse it remotely.

## Investigative actions

Check what actions were executed using the access-key. Check if the IAM role was assumed by a different identity.

## Variations (fields that differ from the rule above)

### Suspicious usage of AWS service token
Sev: Medium
