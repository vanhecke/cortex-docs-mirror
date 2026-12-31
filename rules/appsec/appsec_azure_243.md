# Azure Machine learning workspace is not configured with private endpoint misconfiguration detected i
RuleID: APPSEC_AZURE_243
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep
Prov: AZURE
MappedRule: fb6849b4-d54a-4c95-a227-06a5ca1971e7
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-azure-243

## Impact

This rule detects whether an Azure Machine Learning workspace is configured with a private endpoint. Configuring a private endpoint for the Azure Machine Learning workspace is recommended to enhance security by restricting network access and preventing public internet access to the workspace.

## How to Fix

Resource: Microsoft.MachineLearningServices/workspaces Arguments: managedNetwork.outboundRules Configure the Azure Machine Learning workspace to use a private endpoint. To achieve this, add an outboundRule with the type set to PrivateEndpoint. This effectively directs traffic to the workspace solely through the secure private network connection. { "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#", "contentVersion": "1.0.0.0", "resources": [ { "type": "Microsoft.MachineLearningServices/workspaces", "apiVersion": "2022-12-01", "name": "fail1", "location": "West US", "properties": { "managedNetwork": { "outboundRules": { "rule1": { + "type": "PrivateEndpoint" } } } } } ] }
