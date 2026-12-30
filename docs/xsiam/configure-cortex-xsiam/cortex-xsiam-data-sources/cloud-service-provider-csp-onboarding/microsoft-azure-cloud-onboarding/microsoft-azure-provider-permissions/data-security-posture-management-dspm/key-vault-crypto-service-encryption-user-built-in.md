# Key Vault Crypto Service Encryption User (Built-in)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Data Security Posture Management (DSPM) permissions > Key Vault Crypto Service Encryption User (Built-in)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Key Vault Crypto Service Encryption User (Built-in) role in the Data Security Posture Management (DSPM) capability.

Microsoft built-in Azure RBAC role granting permission to wrap and unwrap encryption keys via Azure Key Vault. Cortex XSIAM assigns this role whenever DSPM is enabled (in both Cloud Scan and Outpost deployment modes) and uses it to scan SQL servers and databases protected by customer-managed Transparent Data Encryption (TDE) keys.

|  |  |
| --- | --- |
| Created when | DSPM capability is enabled. |
| Assigned to | The customer's Outpost Managed Identity. Not assigned to the Cortex XSIAM Service Principal. |
| Assignment scope | Matches the onboarded scope. |
| Used by | The Outpost scanner to decrypt customer SQL data protected by customer-managed TDE keys, so DSPM can read and classify that data. |
