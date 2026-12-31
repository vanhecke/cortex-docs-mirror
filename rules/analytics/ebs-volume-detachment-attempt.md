# EBS volume detachment attempt
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Cloud Compute Infrastructure (T1578)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/ebs-volume-detachment-attempt

## Description

An attempt was made to detach an AWS EBS volume from an EC2 instance.

## Attacker's goals

Exfiltrate sensitive data stored on the detached volume.

## Investigative actions

Review recent activity related to the identity and the detached volume.

## Variations (fields that differ from the rule above)

### EBS volume detachment attempt using Cloud Formation or Terraform
