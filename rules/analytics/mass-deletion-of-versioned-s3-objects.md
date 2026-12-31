# Mass deletion of versioned S3 objects
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490); Data Destruction (T1485)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mass-deletion-of-versioned-s3-objects

## Description

An identity deleted multiple S3 object versions at a high frequency, considerably more than usual. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.

## Attacker's goals

Adversaries may delete data to prevent the recovery of a corrupted system. They may also aim to interrupt availability to resources.

## Investigative actions

Identify the deleted objects and their containing bucket. Investigate the identity performed the deletion and recent related activity.

## Variations (fields that differ from the rule above)

### Mass deletion of versioned S3 objects from a production account
Sev: Low

**Description:**
An identity deleted multiple S3 object versions from a production account at a high frequency, considerably more than usual. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.

### Mass deletion of versioned S3 objects from a bucket containing sensitive data
Sev: Low

**Description:**
An identity deleted multiple S3 object versions from a bucket containing sensitive data, at a high frequency, considerably more than usual. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.

### Mass deletion of versioned S3 objects deviating from the identity baseline

**Description:**
An identity deleted multiple S3 object versions at a high frequency, considerably more than usual for that identity. This may indicate an attempt to permanently purge historical versions to prevent data recovery, common in ransomware or malicious data destruction attacks.
