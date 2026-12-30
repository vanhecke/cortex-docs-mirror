# AWS CloudWatch log stream deletion

ID: analytics/aws-cloudwatch-log-stream-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Impact (TA0040), Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

An AWS CloudWatch log stream was deleted, this action permanently deletes all the archives associated with this stream.

## Goal

An attacker may change the configuration of the affected resource to remain undetected.

## Response

Check why the identity deleted the log stream. Check which resource is affected by this change.
