# Registry Scan permissions
> Review the Microsoft Azure Registry Scan permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan

Conditional (opt-in). This capability is deployed only when Registry Scanning is enabled. This capability adds container registry pull/read for image scanning. If the Private Registry sub-flow is enabled, the capability also includes a private-endpoint-approval permissions.

The following table lists the roles and policies that Cortex uses for Registry Scan:

| Role or policy | Description | Created when |
|---|---|---|
| [Registry Scanning Role (registryScanningRole-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix.md) | Custom Azure RBAC role granting pull access to Azure Container Registry images and read access to registry metadata. | Registry Scanning capability enabled. |
| [Private Registry Role (azurePrivateRegistryRole-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/private-registry-role-azureprivateregistryrole-suffix.md) | Custom Azure RBAC role granting permission to approve private endpoint connections to Azure Container Registry. | Both private registry connection and registry scanning are active. |
