# Remote usage of EC2 token
Sev: Low
Tactic: Credential Access (TA0006); Initial Access (TA0001)
Tech: Steal Application Access Token (T1528); Unsecured Credentials (T1552); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/remote-usage-of-ec2-token

## Description

An AWS STS token associated with an EC2 instance was used externally, potentially indicating credential exfiltration.

## Attacker's goals

Exfiltrate temporary credentials from the EC2 instance and use them remotely to access AWS resources.

## Investigative actions

Identify the EC2 instance attached to the role and verify whether the API activity originated from that instance. Review the full session activity of the access key to determine the scope and intent of the operations performed. Check if the source IP and ASN are associated with known infrastructure such as VPNs, CI/CD pipelines, or third-party services. Investigate whether the EC2 instance shows signs of compromise.

## Variations (fields that differ from the rule above)

### Suspicious usage of EC2 token
Sev: Medium
