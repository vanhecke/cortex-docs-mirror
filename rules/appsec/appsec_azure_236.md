# Azure Cognitive Services account configured with local authentication misconfiguration detected in c
RuleID: APPSEC_AZURE_236
Sev: LOW
Cat: Public Exposure
Subcat: Admin Interfaces
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 9f9c1a6b-7138-48ae-a910-00a839b614ef
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-azure-236

## Impact

This rule checks whether local authentication is disabled in Azure Cognitive Services accounts. Local authentication, when enabled, allows any authenticated user to make changes, regardless of location. This can be risky because it doesn't enforce additional security measures beyond basic authentication, and can potentially lead to unauthorized access, data breaches, and other security issues. Disabling local authentication strengthens security by requiring users to utilize more secure methods.

## How to Fix

Resource: Microsoft.CognitiveServices/accounts Arguments: disableLocalAuth Set the disableLocalAuth parameter to True for the cognitive services resource. ... "resources": [ { "type": "Microsoft.CognitiveServices/accounts", "kind": "CognitiveServices", ... "properties": { + "disableLocalAuth": True } } ] }
