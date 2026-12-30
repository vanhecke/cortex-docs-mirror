# A cloud identity invoked IAM related persistence operations

ID: analytics/a-cloud-identity-invoked-iam-related-persistence-operations
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Create Account: Cloud Account (T1136.003), Valid Accounts: Cloud Accounts (T1078.004), Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity invoked IAM related persistence operations.

## Goal

Maintain persistence in cloud environments.

## Response

Check what API calls were executed by the identity. Check what cloud resources were affected. Look for signs that the identity is compromised.

## Variation 1: A cloud identity invoked IAM related persistence operations with anomalous indicators

Name: A cloud identity invoked IAM related persistence operations with anomalous indicators
Severity: Medium

## Variation 2: A cloud identity invoked compute instance related persistence operations

Name: A cloud identity invoked compute instance related persistence operations
Description: A cloud identity invoked compute instance related persistence operations.
MITRE: Event Triggered Execution (T1546), Implant Internal Image (T1525), Account Manipulation: Additional Cloud Credentials (T1098.001)

## Variation 3: A cloud identity invoked compute function related persistence operations

Name: A cloud identity invoked compute function related persistence operations
Description: A cloud identity invoked compute function related persistence operations.
MITRE: Event Triggered Execution (T1546)
