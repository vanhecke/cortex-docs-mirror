# Cloud user performed multiple actions that were denied

ID: analytics/cloud-user-performed-multiple-actions-that-were-denied
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087), Permission Groups Discovery (T1069)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

An identity performed multiple actions that were denied, which may indicate it is being misused.

## Goal

Execute various commands to explore the cloud environment.

## Response

Check if the API calls were made by the identity. Check if there are additional calls executed by the identity.

## Variation 1: Cloud non-user identity performed multiple actions that were denied

Name: Cloud non-user identity performed multiple actions that were denied
Severity: Low
