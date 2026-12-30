# Azure Service Fabric cluster not configured with cluster protection level security misconfiguration

ID: appsec/appsec_azure_126
Severity: Low
Tags: cortex-cloud, appsec

Service Fabric provides three levels of protection (None, Sign and EncryptAndSign) for node-to-node communication using a primary cluster certificate. Set the protection level to ensure that all node-to-node messages are encrypted and digitally signed

## Response

Resource: azurerm_service_fabric_cluster Arguments: fabric_settings resource "azurerm_service_fabric_cluster" "example" { ... + azure_active_directory { + tenant_id = "tenant" } ... }
