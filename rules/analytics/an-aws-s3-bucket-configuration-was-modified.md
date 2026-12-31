# An AWS S3 bucket configuration was modified
Sev: Low
Tactic: Impact (TA0040); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Data Encrypted for Impact (T1486)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-s3-bucket-configuration-was-modified

## Description

An AWS S3 bucket configuration has been modified.

## Attacker's goals

Modify storage configuration to detection or allow access to sensitive information.

## Investigative actions

Examine AWS S3 access to identify any suspicious activity.* Check which S3 buckets were affected.
