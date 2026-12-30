# GCP Storage Bucket Configuration Modification

ID: analytics/gcp-storage-bucket-configuration-modification
Severity: Informational
Type: analytics_bioc
MITRE: Data Manipulation: Stored Data Manipulation (T1565.001)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response

A GCP storage bucket configuration has been modified.

## Goal

Manipulate stored data.

## Response

Check if there were any services/procedures affected by the modification. Check what other actions were taken by the identity that modified the configuration.
