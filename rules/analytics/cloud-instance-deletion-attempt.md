# Cloud instance deletion attempt

ID: analytics/cloud-instance-deletion-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Modify Cloud Compute Infrastructure: Delete Cloud Instance (T1578.003)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

An attempt was made to delete a cloud compute instance.

## Goal

To remove evidence or disrupt operations.

## Response

Review recent activity associated with the identity and the deleted instance.

## Variation 1: Cloud instance deletion attempt using Cloud Formation or Terraform

Name: Cloud instance deletion attempt using Cloud Formation or Terraform
