# AWS Backup recovery point deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-backup-recovery-point-deletion

## Description

An attempt was made to delete an AWS Backup recovery point.

## Attacker's goals

Adversaries may delete backup recovery points to prevent system recovery after compromise.

## Investigative actions

Identify the deleted recovery point and its associated resource. Investigate the identity that performed the deletion and review recent related activity.
