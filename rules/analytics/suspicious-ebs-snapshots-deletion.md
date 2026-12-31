# Suspicious EBS snapshots deletion
Sev: Low
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-ebs-snapshots-deletion

## Description

An identity deleted multiple EBS snapshots from the project, considerably more than usual.

## Attacker's goals

Adversaries may delete data to prevent the recovery of a corrupted system.

## Investigative actions

Identify the deleted snapshots and their associated resources. Investigate the identity that performed the deletion and review recent related activity.

## Variations (fields that differ from the rule above)

### A non administrative identity successfully deleted multiple snapshots from a project
Sev: Medium
