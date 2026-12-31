# Azure Data Factory (V2) configured with overly permissive network access misconfiguration detected i
RuleID: APPSEC_AZURE_104
Sev: MEDIUM
Cat: Public Exposure
Subcat: Ingress Controls
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: c181a29b-b48e-4fd1-ab10-80bd7f930093
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-104

## Impact

By ensuring that your Azure Data factory is not public, you can help protect your data from unauthorized access or tampering. Public Azure Data factory instances are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## How to Fix

Resource: azurerm_data_factory Arguments: public_network_enabled resource "azurerm_data_factory" "example" { ... + public_network_enabled = false }
