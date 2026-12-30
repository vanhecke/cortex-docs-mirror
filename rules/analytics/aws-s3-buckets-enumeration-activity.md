# AWS S3 Buckets enumeration activity

ID: analytics/aws-s3-buckets-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Infrastructure Discovery (T1580)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

Enumeration of S3 buckets, suggesting potential cloud storage reconnaissance.

## Goal

Discover available S3 buckets in the environment. Enumerate objects within buckets to determine the type and structure of stored data. Evaluate public access configurations of buckets to identify potential exposure or misconfigurations.

## Response

Identify the identity performing the calls and determine if this behavior aligns with their typical access patterns. Check access control policies and public access settings on the enumerated buckets for misconfigurations or unauthorized access attempts.
