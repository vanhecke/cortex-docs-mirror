# Cloud instance creation attempt

ID: analytics/cloud-instance-creation-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Masquerading (T1036), Modify Cloud Compute Infrastructure: Create Cloud Instance (T1578.002)
Tactics: Stealth (TA0005), Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

An attempt was made to create a cloud compute instance.

## Goal

Create a new cloud instance to evade detection or leverage it for further malicious activity.

## Response

Review recent activity related to the identity and the created cloud instance.

## Variation 1: EC2 instance creation with admin profile, public IP address and external security group

Name: EC2 instance creation with admin profile, public IP address and external security group
Severity: High

## Variation 2: EC2 instance creation with admin profile and public IP address

Name: EC2 instance creation with admin profile and public IP address
Severity: Medium
