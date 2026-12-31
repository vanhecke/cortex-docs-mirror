# An Azure Key Vault was modified
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-key-vault-was-modified

## Description

Azure Key Vault has been modified or deleted by an Identity. This could be an indication of unauthorized access or malicious activity.

## Attacker's goals

* Gain access to sensitive data stored in the Azure Key Vault.

## Investigative actions

Check the Azure Key Vault configuration to identify what changes were made.
