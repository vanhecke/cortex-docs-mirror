# Azure Cognitive Services account is not configured with managed identity misconfiguration detected i

ID: appsec/appsec_azure_238
Severity: Low
Tags: cortex-cloud, appsec

Configuring Azure Cognitive Services accounts with a managed identity enhances security by eliminating the need to store credentials in code or configuration files. It also provides seamless integration with other Azure services and simplifies the management of credentials.

## Response

Resource: Microsoft.CognitiveServices/accounts Arguments: identity.type To fix this issue, ensure that your Azure Cognitive Services account is configured with a managed identity in your ARM configuration. { "resources": [ { "type": "Microsoft.CognitiveServices/accounts", ... "identity": { + "type": "SystemAssigned" }, } ] }
