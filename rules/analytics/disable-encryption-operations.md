# Disable encryption operations

ID: analytics/disable-encryption-operations
Severity: Low
Type: analytics_bioc
MITRE: Data Manipulation (T1565)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Protection Tampering, Data Detection & Response

Encryption was disabled on the servers that host EC2 instances, both for data-at-rest and data-in-transit.

## Goal

Decrypt sensitive data host on EC2 instance, this may be a step in a flow for data exfiltration.

## Response

Check if Identity intended to disable the encryption.
