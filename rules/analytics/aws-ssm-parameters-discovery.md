# AWS SSM parameters discovery

ID: analytics/aws-ssm-parameters-discovery
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006), Cloud Service Discovery (T1526)
Tactics: Credential Access (TA0006), Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud
Tags: SSM Remote Management Analytics

An attempt was made to list parameters stored in AWS SSM.

## Goal

Exfiltrate sensitive secrets stored in SSM parameter store.

## Response

Check if the secrets manager activity aligns with known workflows or automation, or if it indicates abnormal activity. Follow further actions done by the identity.

## Variation 1: Unusual AWS SSM parameters discovery

Name: Unusual AWS SSM parameters discovery
