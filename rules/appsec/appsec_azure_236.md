# Azure Cognitive Services account configured with local authentication misconfiguration detected in c

ID: appsec/appsec_azure_236
Severity: Low
Tags: cortex-cloud, appsec

This rule checks whether local authentication is disabled in Azure Cognitive Services accounts. Local authentication, when enabled, allows any authenticated user to make changes, regardless of location. This can be risky because it doesn't enforce additional security measures beyond basic authentication, and can potentially lead to unauthorized access, data breaches, and other security issues. Disabling local authentication strengthens security by requiring users to utilize more secure methods.

## Response

Resource: Microsoft.CognitiveServices/accounts Arguments: disableLocalAuth Set the disableLocalAuth parameter to True for the cognitive services resource. ... "resources": [ { "type": "Microsoft.CognitiveServices/accounts", "kind": "CognitiveServices", ... "properties": { + "disableLocalAuth": True } } ] }
