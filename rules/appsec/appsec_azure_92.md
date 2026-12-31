# Azure Linux and Windows Virtual Machines does not utilize Managed Disks misconfiguration detected in
RuleID: APPSEC_AZURE_92
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-azure-92

## Impact

Using Azure Managed disk over traditional BLOB based VHD's has more advantage features like Managed disks are by default encrypted, reduces cost over storage accounts and more resilient as Microsoft will manage the disk storage and move around if underlying hardware goes faulty. It is recommended to move BLOB based VHD's to Managed Disks.

## How to Fix

Resource: azurerm_windows_virtual_machine Arguments: storage_os_disk resource "azurerm_windows_virtual_machine" "example" { ... + storage_os_disk { name = "myosdisk1" caching = "ReadWrite" create_option = "FromImage" managed_disk_type = "Standard_LRS" } ... } ", }
