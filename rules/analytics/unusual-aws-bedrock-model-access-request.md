# Unusual AWS Bedrock model access request

ID: analytics/unusual-aws-bedrock-model-access-request
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity requested access to an AWS Bedrock model. MITRE ATLAS Technique: AML.T0012 - Valid Accounts.

## Goal

Gain access to cloud AI/ML resources and services.

## Response

Examine which AWS Bedrock models were affected. Investigate any unusual activity originating from the suspected identity.
