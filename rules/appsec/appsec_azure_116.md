# AKS does not use Azure policies add-on misconfiguration detected in code

ID: appsec/appsec_azure_116
Severity: Low
Tags: cortex-cloud, appsec

Azure Policy Add-on for AKS extends Gatekeeper v3, an admission controller webhook for Open Policy Agent (OPA), to apply at-scale enforcements and safeguards on your clusters in a centralized, consistent manner.

## Response

Resource: azurerm_kubernetes_cluster Arguments: addon_profile.azure_policy.enabled resource "azurerm_kubernetes_cluster" "example" { ... + addon_profile { + azure_policy { + enabled = true } } }
