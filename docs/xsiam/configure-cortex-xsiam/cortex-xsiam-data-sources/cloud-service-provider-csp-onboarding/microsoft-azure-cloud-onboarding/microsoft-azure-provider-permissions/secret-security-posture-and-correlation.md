# Secret Security Posture and Correlation permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Secret Security Posture and Correlation permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure Secret Security Posture and Correlation permissions that Cortex XSIAM requests during cloud onboarding, organized by role and policy.

Opt-in. When you enable the **Secret Security Posture and Correlation** capability, Cortex XSIAM provisions a read-only role that lets it inventory the keys and certificates stored in your Azure key vaults. Cortex XSIAM uses this data to assess the security posture of your secrets, detect misconfigurations, and correlate secrets across cloud resources, source code, and runtime environments. The capability is off by default.

The role contains Azure data actions. Azure doesn't allow custom roles with data actions at management group scope, so Cortex XSIAM defines and assigns the role in each subscription:

* **Subscription scope:** The authentication template creates the role in the subscription.
* **Management group or tenant scope:** The Azure policy deploys the role into each subscription, including subscriptions that you create after onboarding. When you enable this capability at these scopes, Cortex XSIAM also creates the Azure policy and its roles. For details, see [Automatic subscription deployment (Azure Policy) permissions](base.md) and [Automated deployment per subscription with Azure policy](../onboard-microsoft-azure.md).

> **Note:** If you onboarded before this capability became optional, your connector already has this role, and Cortex XSIAM keeps the capability turned on for it.

The following table lists the roles and policies that Cortex XSIAM uses for Secret Security Posture and Correlation:

| Role or policy | Description | Created when |
| --- | --- | --- |
| [Key Vault Asset Discovery Role (assetDiscoveryKeyVaultRole-{suffix})](secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix.md) | Custom Azure RBAC role that grants read access to the keys, certificates, and key rotation policies in your Azure key vaults. | Secret Security Posture and Correlation capability enabled. |
