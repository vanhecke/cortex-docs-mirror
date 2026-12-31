# Automatic OS image patching is disabled for Virtual Machine scale sets misconfiguration detected in
RuleID: APPSEC_AZURE_95
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-azure-95

## Impact

This rule enforces enabling automatic OS image patching on Virtual Machine Scale Sets to always keep Virtual Machines secure by safely applying latest security patches every month.

## How to Fix

Resource: azurerm_virtual_machine_scale_set Arguments: automatic_os_upgrade resource "azurerm_virtual_machine_scale_set" "example" { ... + automatic_os_upgrade = true ... }
