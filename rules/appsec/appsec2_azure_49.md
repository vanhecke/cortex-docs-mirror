# Azure Machine learning workspace configured with overly permissive network access misconfiguration d
RuleID: APPSEC2_AZURE_49
Sev: HIGH
Cat: Public Exposure
Subcat: Ingress Controls
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 73f6928e-f03e-42a7-8bbf-348a0c029f63
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec2-azure-49

## Impact

This rule detects whether the Azure Machine Learning workspace is configured with overly permissive network access. Such unrestricted access creates security vulnerabilities. Excessive network access permissions allow individuals or systems to access and potentially manipulate the workspace, allowing malicious actors to exploit these weaknesses to gain unauthorized access potentially leading to data breaches or manipulation of the machine learning process itself. This unauthorized access could compromise models, leading to flawed outputs or biased results. Additionally, sensitive data stored or processed within the workspace might be exfiltrated if network access isn't properly restricted.

## How to Fix

{ "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#", "contentVersion": "1.0.0.0", "resources": [ { "type": "Microsoft.MachineLearningServices/workspaces", "apiVersion": "2022-12-01", ... "properties": { + "publicNetworkAccess": "Disabled" } } ] }
