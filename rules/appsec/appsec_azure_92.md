# Azure Linux and Windows Virtual Machines does not utilize Managed Disks misconfiguration detected in

ID: appsec/appsec_azure_92
Severity: Low
Tags: cortex-cloud, appsec

Using Azure Managed disk over traditional BLOB based VHD's has more advantage features like Managed disks are by default encrypted, reduces cost over storage accounts and more resilient as Microsoft will manage the disk storage and move around if underlying hardware goes faulty. It is recommended to move BLOB based VHD's to Managed Disks.

## Response

Resource: azurerm_windows_virtual_machine Arguments: storage_os_disk resource "azurerm_windows_virtual_machine" "example" { ... + storage_os_disk { name = "myosdisk1" caching = "ReadWrite" create_option = "FromImage" managed_disk_type = "Standard_LRS" } ... } ", }
