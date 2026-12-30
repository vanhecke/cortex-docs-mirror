# AWS EC2 instance exported into S3

ID: analytics/aws-ec2-instance-exported-into-s3
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Stealth Tactics, Data Detection & Response

A running or stopped instance was exported to an Amazon S3 bucket.

## Goal

An attack may exfiltrate data from an EC2 instance to an S3 bucket outside the account.

## Response

Check the identity that exported the instance. Check to which S3 bucket the EC2 was exported into. Check the S3 bucket permission and policy.
