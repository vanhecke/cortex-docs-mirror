# Storage Account name does not follow naming rules misconfiguration detected in code
RuleID: APPSEC_AZURE_43
Sev: LOW
Cat: Storage
Subcat: Permissions
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-43

## Impact

Azure has the following rules for naming your storage account: Names must be between 3 and 24 characters long Names may contain numbers and lowercase letters only Your storage account name must be unique This rule ensures that you have not provided an invalid name for your Storage Account.

## How to Fix

resource "azurerm_storage_account" "camel_case" { - name = "this-Is-Wrong" + name = "thisisright" }
