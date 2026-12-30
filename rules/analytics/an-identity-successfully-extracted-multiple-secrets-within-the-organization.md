# An identity successfully extracted multiple secrets within the organization

ID: analytics/an-identity-successfully-extracted-multiple-secrets-within-the-organization
Severity: Low
Type: analytics
MITRE: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log
Modules: Cloud

An identity successfully dumped multiple secrets from the project. This may indicate an attacker's attempt to dump sensitive information from the cloud environment.

## Goal

Collect secrets from the cloud environment.

## Response

Check the accessed secrets' designation. Verify that the identity did not dump any sensitive information that it shouldn't.

## Variation 1: An identity successfully enumerated and extracted multiple secrets within the organization

Name: An identity successfully enumerated and extracted multiple secrets within the organization
Severity: Medium

## Variation 2: An identity successfully extracted multiple secrets within the organization across multiple regions

Name: An identity successfully extracted multiple secrets within the organization across multiple regions
Severity: Medium
