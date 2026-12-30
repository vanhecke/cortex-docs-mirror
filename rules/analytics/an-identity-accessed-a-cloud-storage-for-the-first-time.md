# An identity accessed a cloud storage for the first time

ID: analytics/an-identity-accessed-a-cloud-storage-for-the-first-time
Severity: Informational
Type: analytics_bioc
MITRE: Data from Cloud Storage (T1530), Automated Exfiltration (T1020)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration

An identity accessed a cloud storage resource for the first time.

## Goal

Exfiltrate data from the cloud environment.

## Response

Review the identity that invoked the operation. Verify the accessed resource and ensure it does not contain sensitive data.
