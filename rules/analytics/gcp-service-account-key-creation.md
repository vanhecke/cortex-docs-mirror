# GCP Service Account key creation

ID: analytics/gcp-service-account-key-creation
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Non-Human Identity Analytics

A GCP service account key was created. An attacker might use this technique to evade detection.

## Goal

Persistence using the created key.

## Response

Check what actions were taken using the newly created service account key. Check what other actions were taken by the identity that created the key.
