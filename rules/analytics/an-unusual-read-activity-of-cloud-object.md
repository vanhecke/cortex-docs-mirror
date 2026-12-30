# An unusual read activity of cloud object

ID: analytics/an-unusual-read-activity-of-cloud-object
Severity: Informational
Type: analytics_bioc
MITRE: Data from Cloud Storage (T1530), Automated Exfiltration (T1020)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration

An identity accessed a cloud object filetype for the first time.

## Goal

Exfiltrate data from the cloud environment.

## Response

Check the identity which invoked the operation. Check the accessed resource and verify it doesn't contain sensitive data.
