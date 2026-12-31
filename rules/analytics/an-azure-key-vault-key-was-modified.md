# An Azure Key Vault key was modified
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-key-vault-key-was-modified

## Description

An Azure Key Vault key was modified.

## Attacker's goals

Gain access to sensitive data stored in the Azure Key Vault.

## Investigative actions

Check the Azure Key Vault configuration to identify what changes were made.
