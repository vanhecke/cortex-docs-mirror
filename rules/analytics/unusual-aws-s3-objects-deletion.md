# Unusual AWS S3 objects deletion

ID: analytics/unusual-aws-s3-objects-deletion
Severity: Informational
Type: analytics
MITRE: Inhibit System Recovery (T1490), Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An identity deleted multiple S3 bucket objects from the project, considerably more than usual.

## Goal

Adversaries may delete data to prevent the recovery of a corrupted system. They may also aim to interrupt availability to resources.

## Response

Identify the deleted objects and their containing bucket. Investigate the identity that performed the deletion and review recent related activity.

## Variation 1: An identity permanently deleted multiple S3 objects from a project

Name: An identity permanently deleted multiple S3 objects from a project
Severity: Medium

## Variation 2: A non administrative identity deleted multiple S3 objects from a project

Name: A non administrative identity deleted multiple S3 objects from a project
Severity: Low
