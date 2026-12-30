# AWS Guard-Duty detector deletion

ID: analytics/aws-guard-duty-detector-deletion
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

AWS Guard-Duty detector was deleted.

## Goal

This action may assist an attacker to evade detection.

## Response

Check why the identity deleted the detector. Check what resources are relevant to the deleted detector.
