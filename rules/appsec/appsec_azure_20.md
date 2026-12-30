# Azure Microsoft Defender for Cloud security contact phone number is not set misconfiguration detecte

ID: appsec/appsec_azure_20
Severity: Low
Tags: cortex-cloud, appsec

Microsoft reaches out to the designated security contact in case its security team finds that the organization's resources are compromised. This ensures that the correct people are aware of any potential compromise and can mitigate the risk in a timely fashion. We recommend you provide a security contact phone number, but before taking any action make sure that the information provided is valid because the communication is not digitally signed.

## Response

Resource: azurerm_security_center_contact Arguments: phone resource "azurerm_security_center_contact" "example" { email = "contact@example.com" phone = "+1-555-555-5555" }
