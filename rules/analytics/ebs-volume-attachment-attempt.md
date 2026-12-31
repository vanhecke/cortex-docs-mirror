# EBS volume attachment attempt
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Cloud Compute Infrastructure (T1578)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/ebs-volume-attachment-attempt

## Description

An attempt was made to attach an EBS volume to an EC2 instance.

## Attacker's goals

Attach a volume to a cloud instance to exfiltrate sensitive data stored on EBS volumes.

## Investigative actions

Review recent activity related to the identity, the attached volume and the cloud instance.

## Variations (fields that differ from the rule above)

### EBS volume attachment attempt for volume with sensitive data
Sev: Low

**Description:**
An attempt was made to attach an EBS volume with sensitive data to an EC2 instance.

### EBS volume attachment attempt using Cloud Formation or Terraform
