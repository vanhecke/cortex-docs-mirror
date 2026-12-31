# Azure Key Vault modification
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/azure-key-vault-modification

## Description

Azure Key Vault modifications can be crucial as it stores secrets e.g. encryption keys, certifications, etc.

## Attacker's goals

Exfiltrate information, persistence on existing users or damage critical accounts.

## Investigative actions

Check the identity actions before or after the Key Vault modification. Find which credentials were modified and their usage.
