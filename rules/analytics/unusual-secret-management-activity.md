# Unusual secret management activity

ID: analytics/unusual-secret-management-activity
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552), Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A cloud Identity performed a secret management operation for the first time.

## Goal

Abuse exposed secrets to gain access to restricted cloud resources and applications.

## Response

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive secret management operation that it shouldn't.

## Variation 1: Unusual secret management activity with anomalous indicators

Name: Unusual secret management activity with anomalous indicators
Severity: Medium
