# EBS snapshots were created from an EC2 instance

ID: analytics/ebs-snapshots-were-created-from-an-ec2-instance
Severity: Informational
Type: analytics_bioc
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: AWS Audit Log
Modules: Cloud

One or more EBS snapshots were created from an EC2 instance.

## Goal

Clone existing compute volumes for exfiltration purposes. This action may be a preliminary action before downloading snapshot blocks or creating volumes from the snapshots.

## Response

Confirm that the identity intended to create the described snapshots. Monitor the source instance for additional suspicious activities. Follow further actions done by the identity.

## Variation 1: EBS snapshots were created from an EC2 instance attached one or more volumes with sensitive data

Name: EBS snapshots were created from an EC2 instance attached one or more volumes with sensitive data
Severity: Low
Description: One or more EBS snapshots were created from an EC2 instance. The instance has one or more volumes attached containing sensitive data.

## Variation 2: An unusual creation of EBS snapshots from an EC2 instances

Name: An unusual creation of EBS snapshots from an EC2 instances
Severity: Low
Description: One or more EBS snapshots were created from an EC2 instance. The operation was not performed by this identity in the last 30 days.
