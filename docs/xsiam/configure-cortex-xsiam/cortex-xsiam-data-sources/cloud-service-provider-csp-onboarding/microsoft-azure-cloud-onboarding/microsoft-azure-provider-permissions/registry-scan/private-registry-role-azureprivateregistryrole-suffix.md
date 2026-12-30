# Private Registry Role (azurePrivateRegistryRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Registry Scan permissions > Private Registry Role (azurePrivateRegistryRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Private Registry Role (azurePrivateRegistryRole-{suffix}) in the Registry Scan capability.

Custom Azure RBAC role granting permission to approve private endpoint connections to Azure Container Registry. Used to enable Cortex XSIAM to reach customer registries that have public network access disabled.

|  |  |
| --- | --- |
| Created when | Both private registry connection and registry scanning are active. |
| Assigned to | Cortex XSIAM Service Principal. |
| Assignment scope | Subscription. |
| Used by | Cortex XSIAM, to approve private endpoint connections so it can pull images from registries that have public access disabled. |

**`azurePrivateRegistryRole-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| Microsoft.ContainerRegistry/registries/PrivateEndpointConnectionsApproval/action | Approve private endpoint connections to container registries. Cortex XSIAM uses this permission to enable private connectivity for registry scanning, invoked only when a security policy violation is detected. |
