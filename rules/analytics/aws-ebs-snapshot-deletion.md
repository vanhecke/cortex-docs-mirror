# AWS EBS snapshot deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-ebs-snapshot-deletion

## Description

An attempt was made to delete an EBS snapshot.

## Attacker's goals

Adversaries may delete data to prevent the recovery of a corrupted system.

## Investigative actions

Identify the deleted snapshot and its associated resource. Investigate the identity that performed the deletion and review recent related activity.
