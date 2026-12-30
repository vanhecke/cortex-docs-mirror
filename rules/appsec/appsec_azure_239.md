# Azure Synapse workspace administrator login password exposed misconfiguration detected in code

ID: appsec/appsec_azure_239
Severity: Medium
Tags: cortex-cloud, appsec

This rule detects whether the administrator login password for an Azure Synapse workspace is exposed, checking for any instances where the password might be publicly accessible or improperly stored. Keeping administrator credentials secure is essential for maintaining the overall security and integrity of the Azure environment. Exposing such sensitive information can lead to unauthorized access, data breaches, and potential misuse of resources.

## Response

Resource: Microsoft.Synapse/workspaces Arguments: sqlAdministratorLoginPassword This example shows the ARM template configuration for an Azure Synapse workspace with the sqlAdministratorLogin and sqlAdministratorLoginPassword properties removed to prevent hardcoding sensitive information. { ... "resources": [ { "type": "Microsoft.Synapse/workspaces", ... "properties": { - "sqlAdministratorLogin": "sqladminuser", - "sqlAdministratorLoginPassword": "H@Sh1CoR3!",
