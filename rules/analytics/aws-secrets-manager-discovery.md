# AWS Secrets Manager discovery

ID: analytics/aws-secrets-manager-discovery
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006), Cloud Service Discovery (T1526)
Tactics: Credential Access (TA0006), Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

An attempt was made to list secrets from AWS Secrets Manager.

## Goal

Exfiltrate sensitive secrets stored in AWS Secrets Manager.

## Response

Check if the secrets manager activity aligns with known workflows or automation, or if it indicates abnormal activity. Follow further actions done by the identity.

## Variation 1: Unusual AWS Secrets Manager discovery

Name: Unusual AWS Secrets Manager discovery
