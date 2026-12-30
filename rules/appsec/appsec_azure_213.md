# Azure App Service Health Check Missing misconfiguration detected in code

ID: appsec/appsec_azure_213
Severity: Low
Tags: cortex-cloud, appsec

Ensure that App Service configures health check

## Response

Resources: azurerm_app_service azurerm_linux_web_app azurerm_windows_web_app Arguments: site_config/[0]/health_check_path Ensure that the /health endpoint or any other endpoint you define responds with appropriate health status. This response will be used by Azure App Service to make routing decisions. resource "azurerm_app_service" "example" { name = "example-app-service" # ... other configurations ... site_config { + health_check_path = "/health" # Set a path that determines the health of the app. # ... other configurations ... } # ... other configurations ... }
