# Unusual AWS S3 objects deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490); Data Destruction (T1485)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-aws-s3-objects-deletion

## Description

An identity deleted multiple S3 bucket objects from the project, considerably more than usual.

## Attacker's goals

Adversaries may delete data to prevent the recovery of a corrupted system. They may also aim to interrupt availability to resources.

## Investigative actions

Identify the deleted objects and their containing bucket. Investigate the identity that performed the deletion and review recent related activity.

## Variations (fields that differ from the rule above)

### An identity permanently deleted multiple S3 objects from a project
Sev: Medium

### A non administrative identity deleted multiple S3 objects from a project
Sev: Low
