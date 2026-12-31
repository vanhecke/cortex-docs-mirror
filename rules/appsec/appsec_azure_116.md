# AKS does not use Azure policies add-on misconfiguration detected in code
RuleID: APPSEC_AZURE_116
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-116

## Impact

Azure Policy Add-on for AKS extends Gatekeeper v3, an admission controller webhook for Open Policy Agent (OPA), to apply at-scale enforcements and safeguards on your clusters in a centralized, consistent manner.

## How to Fix

Resource: azurerm_kubernetes_cluster Arguments: addon_profile.azure_policy.enabled resource "azurerm_kubernetes_cluster" "example" { ... + addon_profile { + azure_policy { + enabled = true } } }
