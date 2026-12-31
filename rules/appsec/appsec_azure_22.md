# Azure Microsoft Defender for Cloud email notification for subscription owner is not set misconfigura
RuleID: APPSEC_AZURE_22
Sev: LOW
Cat: Monitoring
Subcat: Alerting And Notifications
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: acc69a5f-d633-4a07-8697-c1ec2344788e
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-azure-22

## Impact

Enabling security alert emails to subscription owners ensures that they receive security alert emails from Microsoft. This ensures that they are aware of any potential security issues and can mitigate the risk identified in a timely fashion. We recommend set security alert emails to be sent to subscription owners.

## How to Fix

Resource: azurerm_security_center_contact Arguments: alerts_to_admins resource "azurerm_security_center_contact" "example" { ... + alerts_to_admins = true }
