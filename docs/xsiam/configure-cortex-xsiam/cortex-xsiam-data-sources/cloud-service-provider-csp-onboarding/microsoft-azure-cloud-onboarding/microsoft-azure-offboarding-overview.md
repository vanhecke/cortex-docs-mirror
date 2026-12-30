# Microsoft Azure offboarding overview

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure offboarding overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-offboarding-overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-offboarding-overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-offboarding-overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-offboarding-overview
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-offboarding-overview
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: This section contains the technical procedures required to safely decommission and offboard your Cortex XSIAM resources in Microsoft Azure.

When you delete an Azure cloud instance from Cortex XSIAM, the cloud instance is removed from the platform. However, the Azure resources created during onboarding, including role assignments, role definitions, diagnostic settings, deployment stacks, resource groups, and managed identities, remain in your Azure environment until you explicitly clean them up.

The offboarding method depends on two factors:

* The scope at which the cloud instance was onboarded (subscription, management group, tenant, or tenant with Entra ID only).
* The template type used during onboarding (ARM or Terraform).

Use the table below to identify the correct offboarding procedure for your Microsoft Azure cloud instance.

| Onboarding scope | Template type | Procedure |
| --- | --- | --- |
| All scopes | Terraform | [Offboard Terraform-based Azure deployments (all scopes)](microsoft-azure-offboarding-overview/offboard-terraform-based-azure-deployments-all-scopes.md) |
| Subscription | ARM | [Offboard Azure subscription (ARM)](microsoft-azure-offboarding-overview/offboard-azure-subscription-arm.md) |
| Management group or tenant | ARM | [Offboard Azure management group or tenant scope (ARM)](microsoft-azure-offboarding-overview/offboard-azure-management-group-or-tenant-scope-arm.md) |
| Tenant (Entra ID only) | ARM | [Offboard Azure tenant with Entra ID only](microsoft-azure-offboarding-overview/offboard-azure-tenant-with-entra-id-only.md) |
