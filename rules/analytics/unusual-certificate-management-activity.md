# Unusual certificate management activity

ID: analytics/unusual-certificate-management-activity
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Private Keys (T1552.004)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity performed a certificate management operation for the first time.

## Goal

Abuse certificate management functionalities to generate valid signed certificates, which enable to launch man-in-the-middle attacks against different services.

## Response

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive certificate management operation that it shouldn't.

## Variation 1: Unusual certificate management activity with anomalous indicators

Name: Unusual certificate management activity with anomalous indicators
Severity: Medium
