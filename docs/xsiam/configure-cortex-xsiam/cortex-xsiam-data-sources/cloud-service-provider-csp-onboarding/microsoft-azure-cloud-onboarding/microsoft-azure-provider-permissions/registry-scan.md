# Registry Scan permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Registry Scan permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure Registry Scan permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Conditional (opt-in). This capability is deployed only when Registry Scanning is enabled. This capability adds container registry pull/read for image scanning. If the Private Registry sub-flow is enabled, the capability also includes a private-endpoint-approval permissions.

The following table lists the roles and policies that Cortex XSIAM uses for Registry Scan:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Registry Scanning Role (registryScanningRole-{suffix})](registry-scan/registry-scanning-role-registryscanningrole-suffix.md) | Custom Azure RBAC role granting pull access to Azure Container Registry images and read access to registry metadata. | Registry Scanning capability enabled. |
| [Private Registry Role (azurePrivateRegistryRole-{suffix})](registry-scan/private-registry-role-azureprivateregistryrole-suffix.md) | Custom Azure RBAC role granting permission to approve private endpoint connections to Azure Container Registry. | Both private registry connection and registry scanning are active. |
