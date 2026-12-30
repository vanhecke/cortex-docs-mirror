# An Azure Key Vault key was modified

ID: analytics/an-azure-key-vault-key-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Key Vault key was modified.

## Goal

Gain access to sensitive data stored in the Azure Key Vault.

## Response

Check the Azure Key Vault configuration to identify what changes were made.
