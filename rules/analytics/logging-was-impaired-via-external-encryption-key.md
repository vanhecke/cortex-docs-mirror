# Logging was impaired via external encryption key

ID: analytics/logging-was-impaired-via-external-encryption-key
Severity: Medium
Type: analytics_bioc
MITRE: Data Manipulation (T1565), Disable or Modify Tools (T1685)
Tactics: Impact (TA0040), Defense Impairment (TA0112)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Log Tampering Analytics

The resource was configured with an external key This might be an attempt to disrupt log inspection.

## Goal

Modifying the key used to encrypt the logs to remain undetected.

## Response

Check the identity that updated the resource configuration. Check the key used to encrypt the logs.
