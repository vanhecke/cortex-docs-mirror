# Data Security Posture Management (DSPM) permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Data Security Posture Management (DSPM) permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure Data Security Posture Management (DSPM) permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Conditional (opt-in). Deployed only when Data Security Posture Management is enabled. This capability assesses how customer data is stored, configured, and protected by reading data-store metadata, sampling data content for classification, and inspecting encryption and network configuration.

The following table lists the roles and policies that Cortex XSIAM uses for Data Security Posture Management (DSPM):

| Role or policy | Description | Created when |
| --- | --- | --- |
| [DSPM Resource Group Connector Role (dspmConnectorRGRole-{suffix})](data-security-posture-management-dspm/dspm-resource-group-connector-role-dspmconnectorrgrole-suffix.md) | Custom Azure RBAC role granting permission to manage scanning infrastructure inside the Cortex XSIAM-created resource group. | DSPM capability enabled. |
| [DSPM Connector Role (dspmConnectorRole-{suffix})](data-security-posture-management-dspm/dspm-connector-role-dspmconnectorrole-suffix.md) | Custom Azure RBAC role granting permission to approve storage account private endpoint connections and read storage blob and file share data. | DSPM capability enabled. |
| [DSPM Read Role (dspmRole-{suffix})](data-security-posture-management-dspm/dspm-read-role-dspmrole-suffix.md) | Custom Azure RBAC role granting read access to customer data-store metadata and the ability to sample data content from supported data services for security posture assessment. | DSPM capability enabled. |
| [Key Vault Crypto Service Encryption User (Built-in)](data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in.md) | Microsoft built-in Azure RBAC role granting permission to wrap and unwrap encryption keys via Azure Key Vault. | DSPM capability is enabled. |
