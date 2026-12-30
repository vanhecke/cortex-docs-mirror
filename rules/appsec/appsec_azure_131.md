# Azure Microsoft Defender for Cloud security alert email notifications is not set misconfiguration de

ID: appsec/appsec_azure_131
Severity: Low
Tags: cortex-cloud, appsec

Azure Security Center recommends adding one valid security contact email address for each Microsoft Azure subscription. Security Center emails designated administrators using the defined security contact in case the Microsoft security team find Azure cloud resources are compromised.

## Response

Resource: azurerm_security_center_contact Arguments: email - (Required) The email of the Security Center Contact. resource "azurerm_security_center_contact" "example" { + email = "contact@example.com" ... }
