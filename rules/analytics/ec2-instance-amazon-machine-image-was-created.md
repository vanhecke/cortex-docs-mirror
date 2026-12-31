# EC2 instance Amazon machine image was created
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ec2-instance-amazon-machine-image-was-created

## Description

Amazon machine image was created from elastic compute cloud instance.

## Attacker's goals

Creating Amazon machine images might be part of elastic compute cloud instance exfiltration chain.

## Investigative actions

Check if {identity_name} to create Amazon machine image. Check if the {cloud_aws_instance_id} instance did not contain any sensitive data.
