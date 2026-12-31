# Cloud instance creation attempt
Sev: Informational
Tactic: Stealth (TA0005); Defense Impairment (TA0112)
Tech: Masquerading (T1036); Modify Cloud Compute Infrastructure: Create Cloud Instance (T1578.002)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-instance-creation-attempt

## Description

An attempt was made to create a cloud compute instance.

## Attacker's goals

Create a new cloud instance to evade detection or leverage it for further malicious activity.

## Investigative actions

Review recent activity related to the identity and the created cloud instance.

## Variations (fields that differ from the rule above)

### EC2 instance creation with admin profile, public IP address and external security group
Sev: High

### EC2 instance creation with admin profile and public IP address
Sev: Medium
