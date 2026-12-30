# Data encryption was disabled

ID: analytics/data-encryption-was-disabled
Severity: Informational
Type: analytics_bioc
MITRE: Weaken Encryption (T1600), Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response

A cloud identity has disabled data encryption.

## Goal

An attacker is trying to access sensitive data in plaintext. An attacker might try to exfiltrate plaintext data to an endpoint controlled by the attacker and avoid detection. An attacker can re-encrypt the data with a key that is available only to the attacker.

## Response

Check if the identity intended to disable data encryption. Check which cloud assets were affected by manipulating the above-mentioned configuration file. Check if the identity performed additional suspicious actions to affected assets.
