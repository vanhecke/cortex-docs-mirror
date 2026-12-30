# An identity disabled bucket logging

ID: analytics/an-identity-disabled-bucket-logging
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Data Detection & Response, Cloud Log Tampering Analytics

An identity disabled bucket logging.

## Goal

Avoid detection by disabling cloud logging capabilities.

## Response

Determine whether this activity was done on purpose. Examine additional API calls made by the identity.
