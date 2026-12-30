# Azure Cognitive Search With Global IP Allowance misconfiguration detected in code

ID: appsec/appsec_azure_210
Severity: Medium
Tags: cortex-cloud, appsec

Ensure Azure Cognitive Search service allowed IPS does not give public Access

## Response

Resource: azurerm_search_service Arguments: allowed_ips resource "azurerm_search_service" "example" { name = "example-search-service" # ... other configurations ... + allowed_ips = [ + "192.168.1.0/24", # A specific trusted CIDR range. + # ... other allowed IPs ... + ] # ... other configurations ... }
