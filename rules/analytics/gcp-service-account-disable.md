# GCP Service Account Disable

ID: analytics/gcp-service-account-disable
Severity: Informational
Type: analytics_bioc
MITRE: Account Access Removal (T1531)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A GCP service account was disabled. An attacker might use this technique to interrupt business procedures and workflows.

## Goal

Account access removal.

## Response

Check if there were any services/procedures affected by the disable operation.
