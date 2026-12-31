# AWS CloudWatch log group deletion
Sev: Informational
Tactic: Impact (TA0040); Defense Impairment (TA0112)
Tech: Data Destruction (T1485); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-cloudwatch-log-group-deletion

## Description

An AWS CloudWatch log group was deleted, this action permanently deletes all the archives associated with this group.

## Attacker's goals

An attacker may change the configuration of the affected resource to remain undetected.

## Investigative actions

Check why the identity deleted the log group. Check what resources were affected by this change.
