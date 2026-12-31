# Azure Key Vault Secrets were modified
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-key-vault-secrets-were-modified

## Description

Azure key vault secrets were modified. A change or deletion of secrets in Azure Key Vault has been detected.

## Attacker's goals

Gain access to confidential data stored in the Azure Key Vault.

## Investigative actions

Investigate what Azure Key Vault Secrets were modified or deleted.* Check for any suspicious activity initiated by the identity.
