# Azure Microsoft Defender for Cloud security alert email notification is not set misconfiguration det
RuleID: APPSEC_AZURE_21
Sev: LOW
Cat: Monitoring
Subcat: Alerting And Notifications
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-azure-21

## Impact

The alert notifications setting within an Azure Security Center contact configuration specifies whether email notifications for high severity alerts are sent to the security contact. Enabling this setting ensures that the designated contacts are promptly informed of high severity security alerts, allowing for a quicker response to potential security incidents.

## How to Fix

Resource: Microsoft.Security/securityContacts Property: properties.alertNotifications { "type": "Microsoft.Security/securityContacts", "apiVersion": "2020-01-01", "name": "default", "properties": { "email": "security_contact@example.com", + "alertNotifications": "On", "phone": "(555) 555-5555", "alertsToAdmins": "Off" // Or "On", depending on organizational requirements } }
