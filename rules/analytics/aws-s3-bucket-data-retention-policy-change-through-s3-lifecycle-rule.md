# AWS S3 bucket data retention policy change through S3 Lifecycle rule

ID: analytics/aws-s3-bucket-data-retention-policy-change-through-s3-lifecycle-rule
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

A retention policy was set on a S3 bucket used by a CloudTrail Trail, using a S3 Lifecycle Rule.

## Goal

Evade detection by automatically deleting audit logs.

## Response

Review the new S3 bucket lifecycle policy. Check The cloud identity activity prior/after to the lifecycle policy modification.
