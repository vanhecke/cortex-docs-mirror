# A cloud storage configuration was modified
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Modify Cloud Compute Infrastructure (T1578)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Public Exposure, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-cloud-storage-configuration-was-modified

## Description

A cloud storage configuration was modified.

## Attacker's goals

An attacker may use this API to grant storage access permission.

## Investigative actions

Check if the identity intended to modify the storage configuration. Check if the identity performed additional malicious operations in the cloud environment.
