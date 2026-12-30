# Azure Kubernetes Cluster (AKS) Nodes Do Not Use Scale Sets misconfiguration detected in code

ID: appsec/appsec_azure_169
Severity: Low
Tags: cortex-cloud, appsec

Ensure Azure Kubernetes Cluster (AKS) nodes use scale sets

## Response

Resource: azurerm_kubernetes_cluster Arguments: default_node_pool/type resource "azurerm_kubernetes_cluster" "example" { ... default_node_pool { ... + type = "AvailabilitySet" } }
