# Managed disks do not use a specific set of disk encryption sets for customer-managed key encryption
RuleID: APPSEC_AZURE_93
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-93

## Impact

Requiring a specific set of disk encryption sets to be used with managed disks give you control over the keys used for encryption at rest. You are able to select the allowed encrypted sets and all others are rejected when attached to a disk.

## How to Fix

Resource: azurerm_managed_disk Arguments: disk_encryption_set_id resource "azurerm_managed_disk" "source" { name = "acctestmd1" location = "West US 2" resource_group_name = azurerm_resource_group.example.name storage_account_type = "Standard_LRS" create_option = "Empty" disk_size_gb = "1" + disk_encryption_set_id = "koko" tags = { environment = "staging" } }
