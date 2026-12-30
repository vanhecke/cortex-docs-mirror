# Active Directory is not used for authentication for Service Fabric misconfiguration detected in code

ID: appsec/appsec_azure_125
Severity: Low
Tags: cortex-cloud, appsec

A Service Fabric cluster requires creating Azure Active Directory (AD) applications to control access to the cluster: one web application and one native application. After the applications are created, you will be required to assign users to read-only and admin roles.

## Response

Resource: azurerm_service_fabric_cluster Arguments: azure_active_directory - (Optional) An azure_active_directory block as defined below. resource "azurerm_service_fabric_cluster" "example" { ... + azure_active_directory { + tenant_id = "tenant" } ... }
