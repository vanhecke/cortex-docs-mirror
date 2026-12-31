# Azure Kubernetes Cluster (AKS) Nodes Do Not Use Scale Sets misconfiguration detected in code
RuleID: APPSEC_AZURE_169
Sev: LOW
Cat: Kubernetes
Subcat: Resource Management
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-azure-169

## Impact

Ensure Azure Kubernetes Cluster (AKS) nodes use scale sets

## How to Fix

Resource: azurerm_kubernetes_cluster Arguments: default_node_pool/type resource "azurerm_kubernetes_cluster" "example" { ... default_node_pool { ... + type = "AvailabilitySet" } }
