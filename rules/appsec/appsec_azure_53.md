# 'public network access enabled' is not set to 'False' for mySQL servers misconfiguration detected in
RuleID: APPSEC_AZURE_53
Sev: MEDIUM
Cat: Public Exposure
Subcat: Database Endpoints
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-53

## Impact

By disabling public network access and only allowing connections from trusted IP addresses or networks, you can help to mitigate these risks and ensure that only authorized users and systems are able to connect to the MySQL server. This can help to protect the server and its data from unauthorized access or attacks, and can help to maintain the confidentiality, integrity, and availability of the server and its resources.

## How to Fix

Resource: azurerm_mysql_server Arguments: public_network_access_enabled resource "azurerm_mysql_server" "examplea" { ... + public_network_access_enabled = false }
