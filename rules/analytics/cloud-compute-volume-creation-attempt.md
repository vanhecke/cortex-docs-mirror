# Cloud compute volume creation attempt

ID: analytics/cloud-compute-volume-creation-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Modify Cloud Compute Infrastructure (T1578), Data from Cloud Storage (T1530)
Tactics: Collection (TA0009), Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

An attempt was made to create an EBS volume.

## Goal

Exfiltrate sensitive data stored on snapshots.

## Response

Review recent activity related to the identity, the created volume and the cloud snapshot.

## Variation 1: Cloud compute volume creation attempt using Cloud Formation or Terraform

Name: Cloud compute volume creation attempt using Cloud Formation or Terraform
