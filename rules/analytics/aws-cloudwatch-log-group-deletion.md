# AWS CloudWatch log group deletion

ID: analytics/aws-cloudwatch-log-group-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Impact (TA0040), Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

An AWS CloudWatch log group was deleted, this action permanently deletes all the archives associated with this group.

## Goal

An attacker may change the configuration of the affected resource to remain undetected.

## Response

Check why the identity deleted the log group. Check what resources were affected by this change.
