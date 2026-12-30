# GCP IAM deny policy creation

ID: analytics/gcp-iam-deny-policy-creation
Severity: Low
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud

An identity created a GCP IAM deny policy.

## Goal

Interrupt availability of cloud resources by inhibiting access to accounts utilized by legitimate users.

## Response

Examine the details of the created deny policy. Review the recent activity of the identity.

## Variation 1: Unusual GCP IAM deny policy creation

Name: Unusual GCP IAM deny policy creation
Severity: Medium
