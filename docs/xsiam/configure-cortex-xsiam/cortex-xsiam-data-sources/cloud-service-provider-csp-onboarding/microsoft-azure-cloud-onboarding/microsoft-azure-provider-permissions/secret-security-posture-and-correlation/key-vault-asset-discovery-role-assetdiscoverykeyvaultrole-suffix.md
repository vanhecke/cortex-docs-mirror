# Key Vault Asset Discovery Role (assetDiscoveryKeyVaultRole-{suffix})

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Secret Security Posture and Correlation permissions > Key Vault Asset Discovery Role (assetDiscoveryKeyVaultRole-{suffix})
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the Key Vault Asset Discovery Role (assetDiscoveryKeyVaultRole-{suffix}) in the Secret Security Posture and Correlation capability

Custom Azure RBAC role that grants read access to the keys, certificates, and key rotation policies in your Azure key vaults. Read-only. The role doesn't grant access to secret values or private key material.

Because this role contains Azure data-plane permissions (`DataActions`), Azure RBAC prohibits assigning it at the management group level. As a result, Cortex XSIAM deploys and assigns this role individually across every subscription within your onboarding scope.

> **Note:** The role name depends on the deployment method: `assetDiscoveryKeyVaultRole-{suffix}` for Azure Resource Manager (ARM) templates, and `AssetDiscoveryKeyVault-{suffix}` for Terraform.

|  |  |
| --- | --- |
| Created when | Secret Security Posture and Correlation capability enabled. |
| Assigned to | Cortex XSIAM Service Principal. |
| Assignment scope | Subscription. At management group or tenant scope, the Azure policy deploys and assigns the role in each subscription. |
| Used by | Cortex XSIAM asset discovery to inventory key vault keys, certificates, and key rotation policies for secret security posture assessment. |

**`assetDiscoveryKeyVaultRole-{suffix}` permissions (data actions):**

| Permission | Description |
| --- | --- |
| Microsoft.KeyVault/vaults/keys/read | List the keys in your Azure key vaults and read their properties, such as key type, size, enabled state, and expiration date. Cortex XSIAM uses this to inventory keys and assess their security posture. For asymmetric keys, the response includes the public key. Private key material is never returned. |
| Microsoft.KeyVault/vaults/certificates/read | List the certificates in your Azure key vaults and read their properties, such as issuer, subject, and validity dates. Cortex XSIAM uses this to inventory certificates and detect issues such as expired or soon-to-expire certificates. This permission does not return the certificate's private key. |
| Microsoft.KeyVault/vaults/keyrotationpolicies/read | Read the rotation policies configured on keys in your Azure key vaults. Cortex XSIAM uses this to assess whether keys follow rotation best practices. |

> **Note:** `Microsoft.KeyVault/vaults/keys/read` also appears as a control-plane action in the Discovery Engine [Actions Role](../discovery-engine/actions-role-cortex-actions-suffix.md). That entry reads key metadata through Azure Resource Manager. The data action in this role reads keys through the Key Vault data plane, which Cortex XSIAM needs for the full secret inventory.
