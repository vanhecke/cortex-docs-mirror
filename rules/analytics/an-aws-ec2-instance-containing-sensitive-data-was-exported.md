# An AWS EC2 instance containing sensitive data was exported

ID: analytics/an-aws-ec2-instance-containing-sensitive-data-was-exported
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Stealth Tactics, Data Detection & Response

A EC2 instance was exported to an S3 bucket. The instance was found to contain sensitive data.

## Goal

An attack may exfiltrate data from an EC2 instance to an S3 bucket outside the account.

## Response

Check the identity that exported the instance. Check to which S3 bucket the EC2 was exported into. Check the S3 bucket permission and policy.
