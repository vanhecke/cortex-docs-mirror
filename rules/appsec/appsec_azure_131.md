# Azure Microsoft Defender for Cloud security alert email notifications is not set misconfiguration de
RuleID: APPSEC_AZURE_131
Sev: LOW
Cat: Monitoring
Subcat: Alerting And Notifications
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 084973b5-bb39-456c-bfef-6ec42c261c59
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-azure-131

## Impact

Azure Security Center recommends adding one valid security contact email address for each Microsoft Azure subscription. Security Center emails designated administrators using the defined security contact in case the Microsoft security team find Azure cloud resources are compromised.

## How to Fix

Resource: azurerm_security_center_contact Arguments: email - (Required) The email of the Security Center Contact. resource "azurerm_security_center_contact" "example" { + email = "contact@example.com" ... }
