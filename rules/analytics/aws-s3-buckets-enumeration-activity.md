# AWS S3 Buckets enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-s3-buckets-enumeration-activity

## Description

Enumeration of S3 buckets, suggesting potential cloud storage reconnaissance.

## Attacker's goals

Discover available S3 buckets in the environment. Enumerate objects within buckets to determine the type and structure of stored data. Evaluate public access configurations of buckets to identify potential exposure or misconfigurations.

## Investigative actions

Identify the identity performing the calls and determine if this behavior aligns with their typical access patterns. Check access control policies and public access settings on the enumerated buckets for misconfigurations or unauthorized access attempts.
