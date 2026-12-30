# Automatic OS image patching is disabled for Virtual Machine scale sets misconfiguration detected in

ID: appsec/appsec_azure_95
Severity: Low
Tags: cortex-cloud, appsec

This rule enforces enabling automatic OS image patching on Virtual Machine Scale Sets to always keep Virtual Machines secure by safely applying latest security patches every month.

## Response

Resource: azurerm_virtual_machine_scale_set Arguments: automatic_os_upgrade resource "azurerm_virtual_machine_scale_set" "example" { ... + automatic_os_upgrade = true ... }
