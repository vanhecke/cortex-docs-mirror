# CloudTrail logging deletion

ID: analytics/cloudtrail-logging-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

CloudTrail logging trail deletion.

## Goal

Evade detection by limiting collected data.

## Response

Verify whether the identity attempted to delete the trail. Determine whether an additional trail needs to be enabled.

## Variation 1: Successful CloudTrail logging deletion by a non-admin identity

Name: Successful CloudTrail logging deletion by a non-admin identity
Severity: Medium

## Variation 2: Successful CloudTrail logging deletion by an unusual identity

Name: Successful CloudTrail logging deletion by an unusual identity
Severity: Low
