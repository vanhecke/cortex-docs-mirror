# Unusual multi-region AWS Resource Explorer searches

ID: analytics/unusual-multi-region-aws-resource-explorer-searches
Severity: Informational
Type: analytics
MITRE: Cloud Infrastructure Discovery (T1580), Account Discovery: Cloud Account (T1087.004)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

An identity performed unusual discovery activity in multiple regions using Resource Explorer's Search operation.

## Goal

Obtain a list of resources that could be targeted for lateral movement.

## Response

Investigate any unusual activity originating from the suspected identity.
