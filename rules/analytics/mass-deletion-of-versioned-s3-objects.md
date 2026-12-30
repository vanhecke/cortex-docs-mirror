# Mass deletion of versioned S3 objects

ID: analytics/mass-deletion-of-versioned-s3-objects
Severity: Informational
Type: analytics
MITRE: Inhibit System Recovery (T1490), Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An identity deleted multiple S3 object versions at a high frequency, considerably more than usual. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.

## Goal

Adversaries may delete data to prevent the recovery of a corrupted system. They may also aim to interrupt availability to resources.

## Response

Identify the deleted objects and their containing bucket. Investigate the identity performed the deletion and recent related activity.

## Variation 1: Mass deletion of versioned S3 objects from a production account

Name: Mass deletion of versioned S3 objects from a production account
Severity: Low
Description: An identity deleted multiple S3 object versions from a production account at a high frequency, considerably more than usual. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.

## Variation 2: Mass deletion of versioned S3 objects from a bucket containing sensitive data

Name: Mass deletion of versioned S3 objects from a bucket containing sensitive data
Severity: Low
Description: An identity deleted multiple S3 object versions from a bucket containing sensitive data, at a high frequency, considerably more than usual. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.

## Variation 3: Mass deletion of versioned S3 objects deviating from the identity baseline

Name: Mass deletion of versioned S3 objects deviating from the identity baseline
Description: An identity deleted multiple S3 object versions at a high frequency, considerably more than usual for that identity. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.
