# Suspicious AWS SSM parameters retrieval activity

ID: analytics/suspicious-aws-ssm-parameters-retrieval-activity
Severity: Informational
Type: analytics
MITRE: Unsecured Credentials (T1552), Data from Cloud Storage (T1530)
Tactics: Credential Access (TA0006), Collection (TA0009)
Data sources: AWS Audit Log
Modules: Cloud
Tags: SSM Remote Management Analytics

An identity dumped multiple AWS SSM parameters from the project. This may indicate an attacker's attempt to dump sensitive information from the cloud environment.

## Goal

Collect secrets from the cloud environment.

## Response

Check the accessed parameters' designation. Verify that the identity did not dump any sensitive information that it shouldn't.

## Variation 1: A non admin identity extracted multiple secrets within the organization across multiple regions

Name: A non admin identity extracted multiple secrets within the organization across multiple regions
Severity: Low
