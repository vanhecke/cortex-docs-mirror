# Cloud compute instance user data script modification

ID: analytics/cloud-compute-instance-user-data-script-modification
Severity: Informational
Type: analytics_bioc
MITRE: Cloud Administration Command (T1651)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

The user data of a cloud compute instance was modified.

## Goal

Execute commands within virtual machines.

## Response

Verify whether this action is expected. Inspect the user data script for malicious content.

## Variation 1: Unusual Cloud compute instance user data script modification

Name: Unusual Cloud compute instance user data script modification
Severity: Low
