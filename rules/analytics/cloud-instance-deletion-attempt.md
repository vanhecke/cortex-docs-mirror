# Cloud instance deletion attempt
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Cloud Compute Infrastructure: Delete Cloud Instance (T1578.003)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-instance-deletion-attempt

## Description

An attempt was made to delete a cloud compute instance.

## Attacker's goals

To remove evidence or disrupt operations.

## Investigative actions

Review recent activity associated with the identity and the deleted instance.

## Variations (fields that differ from the rule above)

### Cloud instance deletion attempt using Cloud Formation or Terraform
