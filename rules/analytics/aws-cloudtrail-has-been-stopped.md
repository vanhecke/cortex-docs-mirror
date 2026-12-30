# AWS CloudTrail has been stopped

ID: analytics/aws-cloudtrail-has-been-stopped
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

A cloud trail logging has been stopped, which indicates that AWS API calls are not recorded in that trail.

## Goal

Evade detection by limiting collected data.

## Response

Verify whether the identity attempted to stop trail logging. Determine if additional trails continue to log activity.

## Variation 1: AWS CloudTrail has been stopped

Severity: Medium

## Variation 2: AWS CloudTrail has been stopped

Severity: Low
