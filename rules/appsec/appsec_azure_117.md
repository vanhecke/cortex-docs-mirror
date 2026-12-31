# Azure AKS cluster is not configured with disk encryption set misconfiguration detected in code
RuleID: APPSEC_AZURE_117
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Terraform, Terraform Plan
Prov: AZURE
MappedRule: 4b83a6a2-c481-4e62-bc78-b45aa8712816
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-117

## Impact

Disk encryption is a security measure that encrypts the data on a disk to protect it from unauthorized access or tampering. When disk encryption is enabled for AKS, it encrypts the data on the disks that are used by the nodes in your cluster. This can help to protect your data from being accessed or modified by unauthorized users, even if the disks are physically stolen or the data is accessed from an unauthorized location.

## How to Fix

Resource: azurerm_kubernetes_cluster Arguments: disk_encryption_set_id resource "azurerm_kubernetes_cluster" "example" { ... + disk_encryption_set_id = "someId" }
