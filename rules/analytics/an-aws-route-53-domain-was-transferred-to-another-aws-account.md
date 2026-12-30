# An AWS Route 53 domain was transferred to another AWS account

ID: analytics/an-aws-route-53-domain-was-transferred-to-another-aws-account
Severity: Informational
Type: analytics_bioc
MITRE: Acquire Infrastructure: Domains (T1583.001)
Tactics: Resource Development (TA0042)
Data sources: AWS Audit Log
Modules: Cloud

An AWS Route 53 domain was transferred to another AWS account.

## Goal

Gain access to DNS records and abuse them for malicious purposes.

## Response

Check if the domain transfer was done by an authorized user.
