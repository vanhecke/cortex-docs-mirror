# Azure App Service Instance Lacks Redundancy misconfiguration detected in code
RuleID: APPSEC_AZURE_212
Sev: LOW
Cat: Public Exposure
Subcat: Resource Health
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-212

## Impact

Azure App Services Plans provide a configurable mechanism to determine how many instances will run your apps. The number of instances directly affects the availability and failover capabilities of your application. For apps running on a single instance, there's an inherent risk: during unplanned interruptions or outages, your app might experience downtime. Although Azure usually self-heals and addresses faulty app service instances, there can be an intermittent interruption during this period, potentially impacting user experience or critical workflows. To enhance the availability and resilience of your application, this rule ensures that there are more than one instances running your app. By doing so, even if one instance faces issues, another instance can seamlessly take over, ensuring continuous operation of the app.

## How to Fix

Resource: azurerm_service_plan Arguments: worker_count resource "azurerm_service_plan" "example" { name = "example-service-plan" # ... other configurations ... + worker_count = 2 # Ensure you're using a minimum of two instances for better availability. # ... other configurations ... }
