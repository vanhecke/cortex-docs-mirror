# GCP Storage Bucket Permissions Modification
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: File and Directory Permissions Modification (T1222)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-storage-bucket-permissions-modification

## Description

A GCP storage bucket's IAM permissions were modified. An attacker might use this technique to expose sensitive data or cause data loss.

## Attacker's goals

Exfiltrate information.

## Investigative actions

Check which data exists in the modified bucket and its classification. Look for events that involve actions for the bucket data.
