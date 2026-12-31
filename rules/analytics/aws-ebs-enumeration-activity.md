# AWS EBS enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-ebs-enumeration-activity

## Description

EBS volume and snapshot enumeration activity, potentially indicating block storage reconnaissance.

## Attacker's goals

Identify existing EBS volumes and snapshots to understand what storage resources are available and in use. Assess if snapshots are shared with other accounts or publicly accessible. Identify potential data exfiltration paths or targets.

## Investigative actions

Review which EBS API calls were executed and their frequency. Analyze the identity performing the actions. Inspect sharing or access configurations of enumerated snapshots.
