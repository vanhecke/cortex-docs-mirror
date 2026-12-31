# Azure Microsoft Defender for Cloud Defender plans is set to Off misconfiguration detected in code
RuleID: APPSEC_AZURE_19
Sev: LOW
Cat: Monitoring
Subcat: Alerting And Notifications
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 6b6fb5a5-38be-4dfd-bf0c-c417418ae388
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-azure-19

## Impact

The standard pricing tier enables threat detection for networks and virtual machines and allows greater defense-in-depth. It provides threat intelligence, anomaly detection, and behavior analytics in the Azure Security Center. Threat detection is provided by the Microsoft Security Response Center (MSRC).

## How to Fix

Resource: azurerm_security_center_subscription_pricing Arguments: tier resource "azurerm_security_center_subscription_pricing" "example" { - tier = "Free" + tier = "Standard" }
