# Azure Key Vault modification

ID: analytics/azure-key-vault-modification
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials (T1552)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud

Azure Key Vault modifications can be crucial as it stores secrets e.g. encryption keys, certifications, etc.

## Goal

Exfiltrate information, persistence on existing users or damage critical accounts.

## Response

Check the identity actions before or after the Key Vault modification. Find which credentials were modified and their usage.
