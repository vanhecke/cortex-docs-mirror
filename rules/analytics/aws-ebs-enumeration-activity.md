# AWS EBS enumeration activity

ID: analytics/aws-ebs-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Infrastructure Discovery (T1580), Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

EBS volume and snapshot enumeration activity, potentially indicating block storage reconnaissance.

## Goal

Identify existing EBS volumes and snapshots to understand what storage resources are available and in use. Assess if snapshots are shared with other accounts or publicly accessible. Identify potential data exfiltration paths or targets.

## Response

Review which EBS API calls were executed and their frequency. Analyze the identity performing the actions. Inspect sharing or access configurations of enumerated snapshots.
