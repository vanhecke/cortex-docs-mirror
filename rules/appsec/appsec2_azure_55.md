# Azure Spring Cloud app end-to-end TLS is disabled misconfiguration detected in code
RuleID: APPSEC2_AZURE_55
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: Terraform, Terraform Plan
Prov: AZURE
MappedRule: 234cc340-0354-499a-b17b-987a3d9fbeb6
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-azure-55

## Impact

This rule detects whether Azure Spring Cloud apps disable end-to-end TLS encryption. Disabling end-to-end TLS leaves your application traffic vulnerable, as data transmitted within your Azure Spring Cloud environment may be exposed to unauthorized access and interception. As a security best practice, it is strongly recommended to enable end-to-end TLS to protect your Spring Cloud application traffic. Enabling end-to-end TLS secures all traffic flowing between the ingress controller and your applications.

## How to Fix

Resource: azurerm_spring_cloud_service, azurerm_spring_cloud_app Arguments: tls_enabled To mitigate this issue, set the tls_enabled attribute to true within your Terraform configurations for Azure Spring Cloud applications. Example: resource "azurerm_spring_cloud_app" "example" { ... + tls_enabled = true }
