# AWS SSM parameters retrieval

ID: analytics/aws-ssm-parameters-retrieval
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log
Modules: Cloud
Tags: SSM Remote Management Analytics

An attempt was made to retrieve parameters stored in AWS SSM.

## Goal

Exfiltrate sensitive secrets stored in AWS SSM parameter store.

## Response

Investigate the purpose of the encrypted parameter and assess the sensitivity of its contents. Check if the access aligns with known workflows or automation, or if it indicates abnormal activity.

## Variation 1: AWS SSM encrypted parameters retrieval

Name: AWS SSM encrypted parameters retrieval
Description: An attempt was made to retrieve encrypted parameters stored in AWS SSM.
