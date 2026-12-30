# Azure Key Vault Secrets were modified

ID: analytics/azure-key-vault-secrets-were-modified
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud

Azure key vault secrets were modified. A change or deletion of secrets in Azure Key Vault has been detected.

## Goal

Gain access to confidential data stored in the Azure Key Vault.

## Response

Investigate what Azure Key Vault Secrets were modified or deleted.* Check for any suspicious activity initiated by the identity.
