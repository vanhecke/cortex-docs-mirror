# Data Security Posture Management (DSPM) permissions
> Review the Microsoft Azure Data Security Posture Management (DSPM) permissions that Cortex XDR requests during cloud onboarding, organized by role and policy.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm

Conditional (opt-in). Deployed only when Data Security Posture Management is enabled. This capability assesses how customer data is stored, configured, and protected by reading data-store metadata, sampling data content for classification, and inspecting encryption and network configuration.

The following table lists the roles and policies that Cortex XDR uses for Data Security Posture Management (DSPM):

| Role or policy | Description | Created when |
|---|---|---|
| [DSPM Resource Group Connector Role (dspmConnectorRGRole-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix.md) | Custom Azure RBAC role granting permission to manage scanning infrastructure inside the Cortex XDR-created resource group. | DSPM capability enabled. |
| [DSPM Connector Role (dspmConnectorRole-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-connector-role-dspmconnectorrole-suffix.md) | Custom Azure RBAC role granting permission to approve storage account private endpoint connections and read storage blob and file share data. | DSPM capability enabled. |
| [DSPM Read Role (dspmRole-{suffix})](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/dspm-read-role-dspmrole-suffix.md) | Custom Azure RBAC role granting read access to customer data-store metadata and the ability to sample data content from supported data services for security posture assessment. | DSPM capability enabled. |
| [Key Vault Crypto Service Encryption User (Built-in)](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in.md) | Microsoft built-in Azure RBAC role granting permission to wrap and unwrap encryption keys via Azure Key Vault. | DSPM capability is enabled. |
