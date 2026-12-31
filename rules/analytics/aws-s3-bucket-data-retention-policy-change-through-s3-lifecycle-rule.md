# AWS S3 bucket data retention policy change through S3 Lifecycle rule
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-s3-bucket-data-retention-policy-change-through-s3-lifecycle-rule

## Description

A retention policy was set on a S3 bucket used by a CloudTrail Trail, using a S3 Lifecycle Rule.

## Attacker's goals

Evade detection by automatically deleting audit logs.

## Investigative actions

Review the new S3 bucket lifecycle policy. Check The cloud identity activity prior/after to the lifecycle policy modification.
