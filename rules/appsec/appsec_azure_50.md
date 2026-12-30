# Virtual Machine extensions are installed misconfiguration detected in code

ID: appsec/appsec_azure_50
Severity: Medium
Tags: cortex-cloud, appsec

Ensure that your Microsoft Azure virtual machines (VMs) do not have extensions installed in order to follow your organization's security and compliance requirements. Azure virtual machine extensions are small cloud applications that provide post-deployment configuration and automation tasks for virtual machines. These extensions run with administrative privileges and could potentially access any configuration file or piece of data on a virtual machine.

## Response

Resource: azurerm_virtual_machine, azurerm_linux_virtual_machine Arguments: allow_extension_operations resource "azurerm_linux_virtual_machine" "example" { ... ~ allow_extension_operations=false }
