# Private Registry Role (azurePrivateRegistryRole-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the Private Registry Role (azurePrivateRegistryRole-{suffix}) in the Registry Scan capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix

Custom Azure RBAC role granting permission to approve private endpoint connections to Azure Container Registry. Used to enable Cortex to reach customer registries that have public network access disabled.

Created when: Both private registry connection and registry scanning are active.
Assigned to: Cortex Service Principal.
Assignment scope: Subscription.
Used by: Cortex, to approve private endpoint connections so it can pull images from registries that have public access disabled.

**`azurePrivateRegistryRole-{suffix}` permissions:**

| Permission | Description |
|---|---|
| Microsoft.ContainerRegistry/registries/PrivateEndpointConnectionsApproval/action | Approve private endpoint connections to container registries. Cortex uses this permission to enable private connectivity for registry scanning, invoked only when a security policy violation is detected. |
