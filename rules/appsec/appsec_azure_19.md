# Azure Microsoft Defender for Cloud Defender plans is set to Off misconfiguration detected in code

ID: appsec/appsec_azure_19
Severity: Low
Tags: cortex-cloud, appsec

The standard pricing tier enables threat detection for networks and virtual machines and allows greater defense-in-depth. It provides threat intelligence, anomaly detection, and behavior analytics in the Azure Security Center. Threat detection is provided by the Microsoft Security Response Center (MSRC).

## Response

Resource: azurerm_security_center_subscription_pricing Arguments: tier resource "azurerm_security_center_subscription_pricing" "example" { - tier = "Free" + tier = "Standard" }
