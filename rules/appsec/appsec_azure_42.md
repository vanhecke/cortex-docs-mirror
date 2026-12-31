# Azure Key Vault is not recoverable misconfiguration detected in code
RuleID: APPSEC_AZURE_42
Sev: LOW
Cat: Storage
Subcat: Backups
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 045f2c23-66af-40ef-a0cf-e04f5cda9843
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-42

## Impact

The key vault contains object keys, secrets and certificates. Accidental unavailability of a key vault can cause immediate data loss or loss of security functions supported by the key vault objects, such as authentication, validation, verification, and non-repudiation. Deleting or purging a key vault leads to immediate data loss as keys encrypting data, including storage accounts, SQL databases, and/or dependent services provided by key vault objects, such as keys, secrets, and certificates. We recommended you make the key vault recoverable by enabling the Do Not Purge and Soft Delete functions. This will prevent accidental deletion by a user running the delete/purge command on the key vault, or an attacker/malicious user does to deliberately to cause disruption.

## How to Fix

Resource: azurerm_key_vault Arguments: soft_delete_enabled + purge_protection_enabled resource "azurerm_key_vault" "example" { ... + purge_protection_enabled = true + soft_delete_retention_days = 7 # Default is 90 }
