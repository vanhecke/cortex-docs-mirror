# GCP IAM Service Account Key Deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-iam-service-account-key-deletion

## Description

A GCP IAM service account key was deleted. An attacker might use this technique to interrupt business operations.

## Attacker's goals

Account access removal.

## Investigative actions

Check which operations were corrupted after the deletion.
