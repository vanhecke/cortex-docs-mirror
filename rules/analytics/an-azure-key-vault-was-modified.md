# An Azure Key Vault was modified

ID: analytics/an-azure-key-vault-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud

Azure Key Vault has been modified or deleted by an Identity. This could be an indication of unauthorized access or malicious activity.

## Goal

* Gain access to sensitive data stored in the Azure Key Vault.

## Response

Check the Azure Key Vault configuration to identify what changes were made.
