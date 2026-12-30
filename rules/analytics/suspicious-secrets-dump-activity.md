# Suspicious secrets dump activity

ID: analytics/suspicious-secrets-dump-activity
Severity: Informational
Type: analytics
MITRE: Unsecured Credentials (T1552), Data from Cloud Storage (T1530), Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
Tactics: Credential Access (TA0006), Collection (TA0009)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

An identity dumped multiple secrets from the project, considerably more than usual. This may indicate an attacker's attempt to dump sensitive information from the cloud environment.

## Goal

Collect secrets from the cloud environment.

## Response

Check the accessed secrets' designation. Verify that the identity did not dump any sensitive information that it shouldn't.

## Variation 1: An identity extracted every secret within the organization across multiple regions

Name: An identity extracted every secret within the organization across multiple regions
Severity: Medium

## Variation 2: An identity extracted multiple secrets within the organization across multiple regions

Name: An identity extracted multiple secrets within the organization across multiple regions
Severity: Low
