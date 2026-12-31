# Unusual key management activity
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-key-management-activity

## Description

A cloud identity performed a key management operation for the first time.

## Attacker's goals

Abuse exposed cryptographic keys to decrypt sensitive information or create digital signatures to craft malicious messages. Using the decrypted information, the attacker may perform additional activities in an evasive manner.

## Investigative actions

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive KMS operation that it shouldn't.

## Variations (fields that differ from the rule above)

### Unusual key management activity with anomalous indicators
Sev: Medium
