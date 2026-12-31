# Azure Cognitive Services account is not configured with managed identity misconfiguration detected i
RuleID: APPSEC_AZURE_238
Sev: LOW
Cat: Public Exposure
Subcat: Admin Interfaces
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 31a53a05-29dd-4681-9d5e-94009e8ce9c6
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-azure-238

## Impact

Configuring Azure Cognitive Services accounts with a managed identity enhances security by eliminating the need to store credentials in code or configuration files. It also provides seamless integration with other Azure services and simplifies the management of credentials.

## How to Fix

Resource: Microsoft.CognitiveServices/accounts Arguments: identity.type To fix this issue, ensure that your Azure Cognitive Services account is configured with a managed identity in your ARM configuration. { "resources": [ { "type": "Microsoft.CognitiveServices/accounts", ... "identity": { + "type": "SystemAssigned" }, } ] }
