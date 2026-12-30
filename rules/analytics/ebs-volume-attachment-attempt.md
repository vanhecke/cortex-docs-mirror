# EBS volume attachment attempt

ID: analytics/ebs-volume-attachment-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Modify Cloud Compute Infrastructure (T1578)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

An attempt was made to attach an EBS volume to an EC2 instance.

## Goal

Attach a volume to a cloud instance to exfiltrate sensitive data stored on EBS volumes.

## Response

Review recent activity related to the identity, the attached volume and the cloud instance.

## Variation 1: EBS volume attachment attempt for volume with sensitive data

Name: EBS volume attachment attempt for volume with sensitive data
Severity: Low
Description: An attempt was made to attach an EBS volume with sensitive data to an EC2 instance.

## Variation 2: EBS volume attachment attempt using Cloud Formation or Terraform

Name: EBS volume attachment attempt using Cloud Formation or Terraform
