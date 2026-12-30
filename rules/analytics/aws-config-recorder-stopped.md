# AWS Config Recorder stopped

ID: analytics/aws-config-recorder-stopped
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

Configuration Recorder was stopped for a resource in AWS Config.

## Goal

An attacker may change the configuration of the affected resource to remain undetected.

## Response

Check the identity which stopped the configuration recording. Check what resources are affected by this change.
