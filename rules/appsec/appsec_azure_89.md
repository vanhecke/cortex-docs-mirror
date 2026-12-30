# Azure cache for Redis has public network access enabled misconfiguration detected in code

ID: appsec/appsec_azure_89
Severity: Low
Tags: cortex-cloud, appsec

By ensuring that your Azure cache for Redis is not public, you can help protect your data from unauthorized access or tampering. Public cache for Redis are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## Response

Resource: azurerm_redis_cache Arguments: public_network_access_enabled resource "azurerm_redis_cache" "example" { ... + public_network_access_enabled = false ... } }
