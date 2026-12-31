# GCP Service Account Disable
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-service-account-disable

## Description

A GCP service account was disabled. An attacker might use this technique to interrupt business procedures and workflows.

## Attacker's goals

Account access removal.

## Investigative actions

Check if there were any services/procedures affected by the disable operation.
