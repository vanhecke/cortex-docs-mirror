# Azure Event Grid domain public network access is enabled misconfiguration detected in code
RuleID: APPSEC_AZURE_106
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-106

## Impact

By ensuring that your Azure Event Grid domain is not public, you can help protect your data from unauthorized access or tampering. Public Azure Event Grid domains are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## How to Fix

Resource: azurerm_eventgrid_domain Arguments: public_network_access_enabled resource "azurerm_eventgrid_domain" "example" { ... + public_network_access_enabled = false }
