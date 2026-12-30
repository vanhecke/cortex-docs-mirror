# Azure Storage Account storing Machine Learning workspace high business impact data is publicly acces

ID: appsec/appsec2_azure_50
Severity: High
Tags: cortex-cloud, appsec

This rule checks whether Azure Storage Accounts for Machine Learning workspaces are publicly accessible. Public access to these accounts storing sensitive business data poses a significant security risk. Leaks or misuse could lead to financial and reputational damage. By ensuring private access, this rule safeguards data confidentiality and integrity.

## Response

Terraform Resource: azurerm_machine_learning_workspace,azurerm_storage_account Arguments: public_network_access_enabled,high_business_impact Block all network access using storage account network rules. Grant access only to authorized users by adding exceptions for specific IP addresses or ranges. resource "azurerm_storage_account" "pass" { ... public_network_access_enabled = false } resource "azurerm_machine_learning_workspace" "pass2" { ... storage_account_id = azurerm_storage_account.pass.id ... high_business_impact = true }
