# Registry Scanning Role (registryScanningRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Registry Scan permissions > Registry Scanning Role (registryScanningRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Registry Scanning Role (registryScanningRole-{suffix}) in the Registry Scan capability.

Custom Azure RBAC role granting pull access to Azure Container Registry images and read access to registry metadata. Read-only on registry data plane.

|  |  |
| --- | --- |
| Created when | Registry Scanning capability enabled. |
| Assigned to | Cortex XSIAM Service Principal. |
| Assignment scope | Subscription. |
| Used by | Cortex XSIAM container-image scanner, on each scan cycle, to fetch images for analysis. |

**`registryScanningRole-{suffix}` permissions:**

| Permission | Description |
| --- | --- |
| Microsoft.ContainerRegistry/registries/pull/read | Read/pull from container registries. Cortex XSIAM uses this for comprehensive asset discovery and security posture assessment across the Azure environment. |
| Microsoft.ContainerRegistry/registries/read | Read the configuration and properties of Azure Container Registry (ACR) instances. Cortex XSIAM uses this to assess container registry security settings such as export configurations as part of automation workflows. This read-only access does not modify any registry resources. |
