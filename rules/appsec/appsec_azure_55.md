# Azure Microsoft Defender for Cloud is set to Off for Servers misconfiguration detected in code
RuleID: APPSEC_AZURE_55
Sev: LOW
Cat: Monitoring
Subcat: Alerting And Notifications
FW: Terraform, Terraform Plan
Prov: AZURE
MappedRule: 3b5a4a78-f4d4-442d-b688-0c299a6305b1
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-azure-55

## Impact

Azure Defender is a cloud workload protection service that utilizes and agent-based deployment to analyze signals from Azure network fabric and the service control plane, to detect threats across all Azure resources. It can also analyze non-Azure resources, utilizing Azure Arc, including those on-premises and in both AWS and GCP (once they've been onboarded). Azure Defender for servers adds threat detection and advanced defenses for Windows and Linux machines.

## How to Fix

Resource: azurerm_security_center_subscription_pricing Arguments: resource_type - (Required) The resource type this setting affects. Ensure that SqlServers is declared to pass this check. resource "azurerm_security_center_subscription_pricing" "example" { tier = "Standard" resource_type = "AppServices,ContainerRegistry,KeyVaults,KubernetesService,SqlServers,SqlServerVirtualMachines,StorageAccounts,VirtualMachines,ARM,DNS" }
