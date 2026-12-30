# EBS volume detachment attempt

ID: analytics/ebs-volume-detachment-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Modify Cloud Compute Infrastructure (T1578)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

An attempt was made to detach an AWS EBS volume from an EC2 instance.

## Goal

Exfiltrate sensitive data stored on the detached volume.

## Response

Review recent activity related to the identity and the detached volume.

## Variation 1: EBS volume detachment attempt using Cloud Formation or Terraform

Name: EBS volume detachment attempt using Cloud Formation or Terraform
