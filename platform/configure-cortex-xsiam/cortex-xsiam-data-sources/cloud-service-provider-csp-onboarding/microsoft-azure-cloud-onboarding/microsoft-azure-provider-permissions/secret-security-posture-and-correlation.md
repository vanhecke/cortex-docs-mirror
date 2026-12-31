# Secret Security Posture and Correlation permissions
> Review the Microsoft Azure Secret Security Posture and Correlation permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/secret-security-posture-and-correlation

Opt-in. When you enable the **Secret Security Posture and Correlation** capability, Cortex provisions a read-only role that lets it inventory the keys and certificates stored in your Azure key vaults. Cortex uses this data to assess the security posture of your secrets, detect misconfigurations, and correlate secrets across cloud resources, source code, and runtime environments. The capability is off by default.

The role contains Azure data actions. Azure doesn't allow custom roles with data actions at management group scope, so Cortex defines and assigns the role in each subscription:

* **Subscription scope:** The authentication template creates the role in the subscription.
* **Management group or tenant scope:** The Azure policy deploys the role into each subscription, including subscriptions that you create after onboarding. When you enable this capability at these scopes, Cortex also creates the Azure policy and its roles. For details, see [Automatic subscription deployment (Azure Policy) permissions](base.md) and Automated deployment per subscription with Azure policy.

**Note:**
If you onboarded before this capability became optional, your connector already has this role, and Cortex keeps the capability turned on for it.

The following table lists the roles and policies that Cortex uses for Secret Security Posture and Correlation:

| Role or policy | Description | Created when |
|---|---|---|
| [Key Vault Asset Discovery Role (assetDiscoveryKeyVaultRole-{suffix})](secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix.md) | Custom Azure RBAC role that grants read access to the keys, certificates, and key rotation policies in your Azure key vaults. | Secret Security Posture and Correlation capability enabled. |
