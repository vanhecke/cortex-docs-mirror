# Registry Scanning Role (registryScanningRole-{suffix})
> Review the Microsoft Azure permissions that Cortex requests for the Registry Scanning Role (registryScanningRole-{suffix}) in the Registry Scan capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan/registry-scanning-role-registryscanningrole-suffix

Custom Azure RBAC role granting pull access to Azure Container Registry images and read access to registry metadata. Read-only on registry data plane.

Created when: Registry Scanning capability enabled.
Assigned to: Cortex Service Principal.
Assignment scope: Subscription.
Used by: Cortex container-image scanner, on each scan cycle, to fetch images for analysis.

**`registryScanningRole-{suffix}` permissions:**

| Permission | Description |
|---|---|
| Microsoft.ContainerRegistry/registries/pull/read | Read/pull from container registries. Cortex uses this for comprehensive asset discovery and security posture assessment across the Azure environment. |
| Microsoft.ContainerRegistry/registries/read | Read the configuration and properties of Azure Container Registry (ACR) instances. Cortex uses this to assess container registry security settings such as export configurations as part of automation workflows. This read-only access does not modify any registry resources. |
