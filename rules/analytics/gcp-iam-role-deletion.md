# GCP IAM Role Deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-iam-role-deletion

## Description

A GCP IAM role was created. An attacker might use this technique to interrupt users' actions.

## Attacker's goals

Inhibit users from accessing resources.

## Investigative actions

Check which users were affected by the role deletion. Check what other actions were taken by the identity that deleted the role.
