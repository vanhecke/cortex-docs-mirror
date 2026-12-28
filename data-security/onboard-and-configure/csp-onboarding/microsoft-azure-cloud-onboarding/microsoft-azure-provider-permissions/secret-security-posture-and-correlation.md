---
description: >-
  Review the Microsoft Azure Secret Security Posture and Correlation permissions
  that Cortex Data Security requests during cloud onboarding, organized by role
  and policy.
tags:
  - cortex-data-security
---

# Secret Security Posture and Correlation permissions

Opt-in. When you enable the **Secret Security Posture and Correlation** capability, Cortex Data Security provisions a read-only role that lets it inventory the keys and certificates stored in your Azure key vaults. Cortex Data Security uses this data to assess the security posture of your secrets, detect misconfigurations, and correlate secrets across cloud resources, source code, and runtime environments. The capability is off by default.

The role contains Azure data actions. Azure doesn't allow custom roles with data actions at management group scope, so Cortex Data Security defines and assigns the role in each subscription:

* **Subscription scope:** The authentication template creates the role in the subscription.
* **Management group or tenant scope:** The Azure policy deploys the role into each subscription, including subscriptions that you create after onboarding. When you enable this capability at these scopes, Cortex Data Security also creates the Azure policy and its roles. For details, see [Automatic subscription deployment (Azure Policy) permissions](base) and [Automated deployment per subscription with Azure policy](../../onboard-microsoft-azure#automated-deployment-per-subscription-with-azure-policy).

{% hint style="info" %}
If you onboarded before this capability became optional, your connector already has this role, and Cortex Data Security keeps the capability turned on for it.
{% endhint %}

The following table lists the roles and policies that Cortex Data Security uses for Secret Security Posture and Correlation:

| Role or policy                                                                                                                                                                   | Description                                                                                                                   | Created when                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Key Vault Asset Discovery Role (assetDiscoveryKeyVaultRole-{suffix})](secret-security-posture-and-correlation/key-vault-asset-discovery-role-assetdiscoverykeyvaultrole-suffix) | Custom Azure RBAC role that grants read access to the keys, certificates, and key rotation policies in your Azure key vaults. | Secret Security Posture and Correlation capability enabled. |
