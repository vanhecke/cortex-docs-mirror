# GCP Logging Bucket Deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response, Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-logging-bucket-deletion

## Description

A GCP logging bucket was deleted. An attacker might delete the bucket to evade detection.

## Attacker's goals

Evade detection.

## Investigative actions

Check which logs were affected by the bucket deletion. Check The cloud identity activity prior/after to the bucket deletion.
