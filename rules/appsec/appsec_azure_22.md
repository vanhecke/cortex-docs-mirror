# Azure Microsoft Defender for Cloud email notification for subscription owner is not set misconfigura

ID: appsec/appsec_azure_22
Severity: Low
Tags: cortex-cloud, appsec

Enabling security alert emails to subscription owners ensures that they receive security alert emails from Microsoft. This ensures that they are aware of any potential security issues and can mitigate the risk identified in a timely fashion. We recommend set security alert emails to be sent to subscription owners.

## Response

Resource: azurerm_security_center_contact Arguments: alerts_to_admins resource "azurerm_security_center_contact" "example" { ... + alerts_to_admins = true }
