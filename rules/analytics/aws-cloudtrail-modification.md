# AWS CloudTrail modification

ID: analytics/aws-cloudtrail-modification
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

An identity updated a CloudTrail trail configuration.

## Goal

Evade detection by limiting collected data.

## Response

Review the activity of the identity that modified the trail's configuration. Check which trail is affected by this change. Verify whether a new destination has been set for log archiving.

## Variation 1: AWS CloudTrail modification

Severity: Medium
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002), Cloud Service Discovery (T1526)
Tactics: Defense Impairment (TA0112), Discovery (TA0007)

## Variation 2: AWS CloudTrail modification

Severity: Low
