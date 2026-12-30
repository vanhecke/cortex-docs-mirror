# AWS principals discovery

ID: analytics/aws-principals-discovery
Severity: Low
Type: analytics_bioc
MITRE: Account Discovery: Cloud Account (T1087.004)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity has enumerated principals.

## Goal

Obtaining a list of principals that could be targeted for lateral movement.

## Response

Investigate any unusual activity originating from the suspected identity.
