# Unusual key management activity

ID: analytics/unusual-key-management-activity
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity performed a key management operation for the first time.

## Goal

Abuse exposed cryptographic keys to decrypt sensitive information or create digital signatures to craft malicious messages. Using the decrypted information, the attacker may perform additional activities in an evasive manner.

## Response

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive KMS operation that it shouldn't.

## Variation 1: Unusual key management activity with anomalous indicators

Name: Unusual key management activity with anomalous indicators
Severity: Medium
