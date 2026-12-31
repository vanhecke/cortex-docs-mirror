# Azure Cognitive Search With Global IP Allowance misconfiguration detected in code
RuleID: APPSEC_AZURE_210
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-210

## Impact

Ensure Azure Cognitive Search service allowed IPS does not give public Access

## How to Fix

Resource: azurerm_search_service Arguments: allowed_ips resource "azurerm_search_service" "example" { name = "example-search-service" # ... other configurations ... + allowed_ips = [ + "192.168.1.0/24", # A specific trusted CIDR range. + # ... other allowed IPs ... + ] # ... other configurations ... }
