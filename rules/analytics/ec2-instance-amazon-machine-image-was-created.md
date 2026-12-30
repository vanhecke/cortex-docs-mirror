# EC2 instance Amazon machine image was created

ID: analytics/ec2-instance-amazon-machine-image-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud

Amazon machine image was created from elastic compute cloud instance.

## Goal

Creating Amazon machine images might be part of elastic compute cloud instance exfiltration chain.

## Response

Check if {identity_name} to create Amazon machine image. Check if the {cloud_aws_instance_id} instance did not contain any sensitive data.
