# Onboarding Managed Identity Role (cortex-mi-role-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the Onboarding Managed Identity Role (cortex-mi-role-{suffix}) in automatic subscription deployment (Azure Policy).
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/onboarding-managed-identity-role-cortex-mi-role-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/onboarding-managed-identity-role-cortex-mi-role-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/onboarding-managed-identity-role-cortex-mi-role-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/onboarding-managed-identity-role-cortex-mi-role-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/base/onboarding-managed-identity-role-cortex-mi-role-suffix

This custom Azure RBAC role contains the permissions needed to deploy Cortex per-subscription deployment artifacts. These artifacts include resource groups, custom roles and role assignments, policy definitions and assignments, Azure Resource Manager (ARM) deployments, and Azure Compute Galleries used by the ADS capability.

[only XSIAM XDR]

Created when: Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding.
Assigned to: Customer-owned onboarding user-assigned managed identity (UAMI) cortex-mi-{suffix}. Not assigned to the Cortex Service Principal. Cortex creates the identity only under the same conditions as this role.
Assignment scope: Management Group (Tenant Root Management Group for Tenant onboarding).
Used by: Azure Policy's deployIfNotExists control plane. Used to deploy Cortex resources into each subscription under the scope. Cortex itself cannot authenticate as the UAMI.

[/only]

[only CLOUD-PM CLOUD-RT DSPM]

Created when: Management group or tenant scope, when at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled. Not created for Entra ID-only onboarding.
Assigned to: Customer-owned onboarding user-assigned managed identity (UAMI) `cortex-mi-{suffix}`. Not assigned to the Cortex Service Principal. Cortex creates the identity only under the same conditions as this role.
Assignment scope: Management Group (Tenant Root Management Group for Tenant onboarding).
Used by: Azure Policy's deployIfNotExists control plane. Used to deploy Cortex resources into each subscription under the scope. Cortex itself cannot authenticate as the UAMI.

[/only]

The Azure Policy definition also lists a role in its `roleDefinitionIds` property. For ARM onboarding, the policy definition lists the built-in Owner role. For Terraform onboarding, the policy definition lists this custom role.

With either method, Cortex assigns only this custom role to the onboarding managed identity, and doesn't assign the Owner role.

**`cortex-mi-role-{suffix}` permissions:**

| Permission | Description |
|---|---|
| Microsoft.Authorization/policyAssignments/delete | Delete Azure Policy assignments used for Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to clean up policy-based deployment assignments during onboarding lifecycle management. |
| Microsoft.Authorization/policyAssignments/read | Read Azure Policy assignments. Azure Policy uses this permission through the onboarding managed identity to check for and manage the Cortex onboarding policy assignments in each subscription. |
| Microsoft.Authorization/policyAssignments/write | Create or update Azure Policy assignments. Azure Policy uses this permission through the onboarding managed identity to deploy the Cortex onboarding policy assignments into each subscription. |
| Microsoft.Authorization/policyDefinitions/delete | Delete Azure Policy definitions used for Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to remove onboarding policy definitions during lifecycle management. |
| Microsoft.Authorization/policyDefinitions/read | Read existing policy definitions. Azure Policy uses this permission through the onboarding managed identity to check whether Cortex resources already exist in a subscription before it deploys or updates them. |
| Microsoft.Authorization/policyDefinitions/write | Create or update Azure Policy definitions for Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to define policies that automate onboarding resource deployment across subscriptions. |
| Microsoft.Authorization/roleAssignments/delete | Delete role assignments created during Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to clean up role assignments during onboarding lifecycle management. |
| Microsoft.Authorization/roleAssignments/read | Read existing role assignments. Azure Policy uses this permission through the onboarding managed identity to check whether Cortex resources already exist in a subscription before it deploys or updates them. |
| Microsoft.Authorization/roleAssignments/write | Create role assignments for Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to assign the required roles to service principals during automated onboarding deployment. |
| Microsoft.Authorization/roleDefinitions/delete | Delete custom role definitions created during Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to clean up custom roles during onboarding lifecycle management. |
| Microsoft.Authorization/roleDefinitions/read | Read existing role definitions. Azure Policy uses this permission through the onboarding managed identity to check whether Cortex resources already exist in a subscription before it deploys or updates them. |
| Microsoft.Authorization/roleDefinitions/write | Create or update custom role definitions for Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to define custom roles with least-privilege permissions during onboarding deployment. |
| Microsoft.Compute/galleries/delete | Delete the Azure Compute Gallery that Cortex creates for agentless disk scanning. Azure Policy uses this permission through the onboarding managed identity to remove an outdated gallery, for example after the gallery moves to a different region. Temporary scan resources inside the gallery, such as image versions, are managed separately by the ADS roles. |
| Microsoft.Compute/galleries/read | Read the Azure Compute Gallery used for agentless disk scanning. Azure Policy uses this permission through the onboarding managed identity to check whether the gallery already exists in a subscription before it deploys or updates the ADS resources. |
| Microsoft.Compute/galleries/write | Create or update the Azure Compute Gallery that Cortex uses for agentless disk scanning. Azure Policy uses this permission through the onboarding managed identity to create the gallery in the Cortex resource group of each subscription when ADS is enabled. |
| Microsoft.Resources/deployments/cancel/action | Cancel an in-progress Azure Resource Manager deployment. Azure Policy uses this permission through the onboarding managed identity to manage onboarding deployments and cancel operations that encounter issues. |
| Microsoft.Resources/deployments/operations/read | Retrieve deployment operation details for Azure Resource Manager deployments. Azure Policy uses this permission through the onboarding managed identity to monitor onboarding deployment progress and troubleshoot provisioning. |
| Microsoft.Resources/deployments/operationStatuses/read | Retrieve deployment operation status for Azure Resource Manager deployments. Azure Policy uses this permission through the onboarding managed identity to track onboarding deployment status and verify successful provisioning. |
| Microsoft.Resources/deployments/read | Retrieve Azure Resource Manager deployment details. Azure Policy uses this permission through the onboarding managed identity to monitor onboarding deployments and verify resource provisioning. |
| Microsoft.Resources/deployments/validate/action | Validate an Azure Resource Manager deployment template before execution. Azure Policy uses this permission through the onboarding managed identity to pre-validate onboarding templates and prevent deployment failures. |
| Microsoft.Resources/deployments/write | Create or update Azure Resource Manager deployments for Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to deploy onboarding resources such as role definitions and role assignments. |
| Microsoft.Resources/subscriptions/read | Read subscription details. Azure Policy uses this permission through the onboarding managed identity to deploy the per-subscription Cortex resources into each subscription under the scope. |
| Microsoft.Resources/subscriptions/resourceGroups/moveResources/action | Move resources between resource groups during Cortex onboarding. Azure Policy uses this permission through the onboarding managed identity to organize onboarding resources into the appropriate resource groups. |
| Microsoft.Resources/subscriptions/resourceGroups/read | Read resource groups. Azure Policy uses this permission through the onboarding managed identity to check whether the Cortex resource group already exists and is up to date in each subscription. |
| Microsoft.Resources/subscriptions/resourceGroups/resources/read | Read the existing resources in a resource group. Azure Policy uses this permission through the onboarding managed identity to check whether Cortex resources already exist in a subscription before it deploys or updates them. |
| Microsoft.Resources/subscriptions/resourceGroups/validateMoveResources/action | Validate resource move operations between resource groups. Azure Policy uses this permission through the onboarding managed identity to pre-validate resource moves and prevent deployment failures during onboarding. |
| Microsoft.Resources/subscriptions/resourceGroups/write | Create or update the Cortex resource group, `cortex-{suffix}`, in each subscription under the scope. Azure Policy uses this permission through the onboarding managed identity to create the resource group that holds the per-subscription Cortex resources. |
