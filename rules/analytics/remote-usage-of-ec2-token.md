# Remote usage of EC2 token

ID: analytics/remote-usage-of-ec2-token
Severity: Low
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528), Unsecured Credentials (T1552), Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Credential Access (TA0006), Initial Access (TA0001)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

An AWS STS token associated with an EC2 instance was used externally, potentially indicating credential exfiltration.

## Goal

Exfiltrate temporary credentials from the EC2 instance and use them remotely to access AWS resources.

## Response

Identify the EC2 instance attached to the role and verify whether the API activity originated from that instance. Review the full session activity of the access key to determine the scope and intent of the operations performed. Check if the source IP and ASN are associated with known infrastructure such as VPNs, CI/CD pipelines, or third-party services. Investigate whether the EC2 instance shows signs of compromise.

## Variation 1: Suspicious usage of EC2 token

Name: Suspicious usage of EC2 token
Severity: Medium
