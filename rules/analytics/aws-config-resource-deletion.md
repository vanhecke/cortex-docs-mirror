# AWS config resource deletion

ID: analytics/aws-config-resource-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud

An AWS config resource deletion this includes: Config rule, organization rule, configuration recorder, remediation configuration, conformance pack, configuration aggregator, delivery channel, retention configuration.

## Goal

An attacker may modify Config configuration to evade detection.

## Response

Check why the identity deleted the configuration. Check what resources are relevant to the deleted config.
