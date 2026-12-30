# AWS Flow Logs deletion

ID: analytics/aws-flow-logs-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

A cloud identity has deleted one or more Flow Logs records.

## Goal

Exfiltrate information.

## Response

Check if the Identity intended to delete the Flow Logs record/s. Check what VPC is affected by this.
