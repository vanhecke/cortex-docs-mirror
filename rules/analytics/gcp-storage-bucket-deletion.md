# GCP Storage Bucket deletion

ID: analytics/gcp-storage-bucket-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response

A GCP bucket was deleted. An attacker might use this technique to destroy business data and its workflows.

## Goal

Data destruction.

## Response

Check which data was deleted from the bucket.

## Variation 1: First time seen deleting a GCP Storage Bucket containing sensitive data

Name: First time seen deleting a GCP Storage Bucket containing sensitive data
Severity: Medium

## Variation 2: GCP Storage Bucket containing sensitive data was deleted

Name: GCP Storage Bucket containing sensitive data was deleted
Severity: Low
