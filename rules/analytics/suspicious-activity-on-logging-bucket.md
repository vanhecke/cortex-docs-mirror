# Suspicious activity on logging bucket

ID: analytics/suspicious-activity-on-logging-bucket
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

An identity performed a suspicious activity on bucket used to store logs.

## Goal

Evade detection by tampering the logs.

## Response

Verify whether the identity attempted to access the bucket. Verify no logs were modified in the bucket.

## Variation 1: Suspicious deletion on CloudTrail logging bucket

Name: Suspicious deletion on CloudTrail logging bucket
Severity: Medium
Description: An identity performed a suspicious activity on bucket used to store CloudTrail logs.

## Variation 2: Suspicious deletion on S3 access logs bucket

Name: Suspicious deletion on S3 access logs bucket
Severity: Medium
Description: An identity performed a suspicious activity on an S3 bucket used to store access logs.
