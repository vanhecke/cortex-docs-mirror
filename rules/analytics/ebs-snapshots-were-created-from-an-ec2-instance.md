# EBS snapshots were created from an EC2 instance
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ebs-snapshots-were-created-from-an-ec2-instance

## Description

One or more EBS snapshots were created from an EC2 instance.

## Attacker's goals

Clone existing compute volumes for exfiltration purposes. This action may be a preliminary action before downloading snapshot blocks or creating volumes from the snapshots.

## Investigative actions

Confirm that the identity intended to create the described snapshots. Monitor the source instance for additional suspicious activities. Follow further actions done by the identity.

## Variations (fields that differ from the rule above)

### EBS snapshots were created from an EC2 instance attached one or more volumes with sensitive data
Sev: Low

**Description:**
One or more EBS snapshots were created from an EC2 instance. The instance has one or more volumes attached containing sensitive data.

### An unusual creation of EBS snapshots from an EC2 instances
Sev: Low

**Description:**
One or more EBS snapshots were created from an EC2 instance. The operation was not performed by this identity in the last 30 days.
