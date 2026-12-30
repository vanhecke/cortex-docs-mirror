# Storage enumeration activity

ID: analytics/storage-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Storage Object Discovery (T1619), Cloud Infrastructure Discovery (T1580)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Stealth Tactics, Data Detection & Response

An identity attempted to discover cloud objects within storage buckets. This might be an attempt by an adversary to find sensitive data stored in cloud storage, which could lead to data theft.

## Goal

Access sensitive data stored in cloud infrastructure.

## Response

Check the identity's role designation in the organization. Identify which storage buckets were enumerated and whether they contained sensitive information.
