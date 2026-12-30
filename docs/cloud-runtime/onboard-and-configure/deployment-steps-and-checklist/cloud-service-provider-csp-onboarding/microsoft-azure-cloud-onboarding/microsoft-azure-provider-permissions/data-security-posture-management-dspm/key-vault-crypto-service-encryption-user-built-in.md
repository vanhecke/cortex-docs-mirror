# Key Vault Crypto Service Encryption User (Built-in)

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Data Security Posture Management (DSPM) permissions > Key Vault Crypto Service Encryption User (Built-in)
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm/key-vault-crypto-service-encryption-user-built-in
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review the Microsoft Azure permissions that Cortex Cloud requests for the Key Vault Crypto Service Encryption User (Built-in) role in the Data Security Posture Management (DSPM) capability.
Microsoft built-in Azure RBAC role granting permission to wrap and unwrap encryption keys via Azure Key Vault. Cortex Cloud assigns this role whenever DSPM is enabled (in both Cloud Scan and Outpost deployment modes) and uses it to scan SQL servers and databases protected by customer-managed Transparent Data Encryption (TDE) keys.

|  |  |
| --- | --- |
| Created when | DSPM capability is enabled. |
| Assigned to | The customer's Outpost Managed Identity. Not assigned to the Cortex Cloud Service Principal. |
| Assignment scope | Matches the onboarded scope. |
| Used by | The Cortex Cloud Outpost scanner to decrypt customer SQL data protected by customer-managed TDE keys, so DSPM can read and classify that data. |
