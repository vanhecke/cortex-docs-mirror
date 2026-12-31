# Microsoft Azure provider permissions
> List of Microsoft Azure provider permissions for Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions, data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions

When you onboard a Microsoft Azure tenant, management group, or subscription, the onboarding wizard generates an authentication template. When you deploy it, the template creates the roles, role assignments, and managed identities that Cortex needs for the capabilities you selected. You don't need to create or assign the permissions for the roles yourself. Review them only to confirm that they meet your organization's security requirements, and then deploy with confidence.

**Note:**
**Note:** If you onboard manually instead of with the template, you must create these roles yourself. See the [Azure manual onboarding guide](../../../../readme~k8s.md).

Each capability page lists its roles, and each role page lists its permissions and their purpose.

[only XSIAM XDR CLOUD-PM DSPM]

| Capability | Description |
|---|---|
| [Discovery Engine](microsoft-azure-provider-permissions/discovery-engine.md) | Mandatory. The Discovery Engine permissions (and Base permissions) form the core of Cortex's visibility and asset inventory capabilities. |
| [Automatic subscription deployment (Azure Policy)](microsoft-azure-provider-permissions/base.md) | Conditional. Cortex uses Azure Policy to deploy the resources that some capabilities need into each subscription under a tenant or management group, including subscriptions added later. Deployed only when ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled, and not for Entra ID-only onboarding. |
| [Log Collection](microsoft-azure-provider-permissions/log-collection.md) | Conditional. Deployed only when the customer enables Audit Logs. |
| [Agentless Disk Scanning (ADS)](microsoft-azure-provider-permissions/agentless-disk-scanning-ads.md) | Conditional. The Agentless Disk Scanning (ADS) permissions enable Cortex to securely analyze virtual machine workloads and storage resources without installing software agents. |
| [Serverless Scan](microsoft-azure-provider-permissions/serverless-scan.md) | Conditional. Deployed only when serverless scanning is enabled. |
| [Registry Scan](microsoft-azure-provider-permissions/registry-scan.md) | Conditional. This capability is deployed only when Registry Scanning is enabled. |
| [Data Security Posture Management (DSPM)](microsoft-azure-provider-permissions/data-security-posture-management-dspm.md) | Conditional. Deployed only when Data Security Posture Management is enabled. |
| [Kubernetes Security](microsoft-azure-provider-permissions/kubernetes-security.md) | Conditional. Cortex onboarding provisions read-only Kubernetes roles that let Cortex assess the posture of your managed Kubernetes clusters. |
| [Secret Security Posture and Correlation](microsoft-azure-provider-permissions/secret-security-posture-and-correlation.md) | Conditional. When you enable the **Secret Security Posture and Correlation** capability, Cortex provisions a read-only role that lets it inventory the keys and certificates stored in your Azure key vaults. |
| [Automations](microsoft-azure-provider-permissions/automations.md) | Conditional. Allows Cortex to automatically remediate misconfigurations on customer Azure resources by modifying networking, storage, compute, identity-protection, and database resource configurations. |

[/only]

[only CLOUD-RT]

| Capability | Description |
|---|---|
| [Discovery Engine](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/discovery-engine.md) | Mandatory. The Discovery Engine permissions (and Base permissions) form the core of the visibility and asset inventory capabilities of Cortex Cloud. |
| [Automatic subscription deployment (Azure Policy)](microsoft-azure-provider-permissions/base.md) | Conditional. Cortex Cloud uses Azure Policy to deploy the resources that some capabilities need into each subscription under a tenant or management group, including subscriptions added later. Deployed only when ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation is enabled, and not for Entra ID-only onboarding. |
| [Log Collection](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/log-collection.md) | Conditional. Deployed only when the customer enables Audit Logs. |
| [Agentless Disk Scanning (ADS)](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/agentless-disk-scanning-ads.md) | Conditional. The Agentless Disk Scanning (ADS) permissions enable Cortex Cloud to securely analyze virtual machine workloads and storage resources without installing software agents. |
| [Serverless Scan](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/serverless-scan.md) | Conditional. Deployed only when serverless scanning is enabled. |
| [Registry Scan](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/registry-scan.md) | Conditional. This capability is deployed only when Registry Scanning is enabled. |
| [Data Security Posture Management (DSPM)](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/data-security-posture-management-dspm.md) | Conditional. Deployed only when Data Security Posture Management is enabled. |
| [Kubernetes Security](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security.md) | Conditional. Cortex Cloud onboarding provisions read-only Kubernetes roles that let Cortex Cloud assess the posture of your managed Kubernetes clusters. |
| [Secret Security Posture and Correlation](microsoft-azure-provider-permissions/secret-security-posture-and-correlation.md) | Conditional. When you enable the **Secret Security Posture and Correlation** capability, Cortex Cloud provisions a read-only role that lets it inventory the keys and certificates stored in your Azure key vaults. |
| [Automations](../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/automations.md) | Conditional. Allows Cortex Cloud to automatically remediate misconfigurations on customer Azure resources by modifying networking, storage, compute, identity-protection, and database resource configurations. |

[/only]

**Warning:**
**Important:** Don't remove or change the permissions that the template creates. Each capability needs all of its permissions. If one is missing, the capability stops working, and the problem might not appear until later, for example during a compliance check. In the **Security Capabilities** section of the cloud instance, the **Permissions** status changes to **Warning**, and the **Missing Permissions** tab lists what's missing.

Take the following into consideration:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* Which permissions are requested depends on your onboarding scope (tenant, management group, or subscription) and the capabilities you select:
  * **Required at all scopes:** Discovery Engine. Discovery Engine provides the asset visibility that all other Cortex capabilities depend on, and you can't deselect it. Onboarding also creates a Cortex resource group and then notifies Cortex that the deployment succeeded. The resource group is `cortex-{suffix}` for subscription onboarding, and `cortex-onboarding-{suffix}` in the subscription that you choose for tenant or management group onboarding. For tenant onboarding, and for management group onboarding with an Azure Resource Manager (ARM) template, Cortex also requests Microsoft Graph application permissions. For details, see [Microsoft Graph Application (GRAPH\_API)](microsoft-azure-provider-permissions/discovery-engine/microsoft-graph-application-graph-api.md).
  * **Conditional on scope and capabilities:** Automatic subscription deployment (Azure Policy). Cortex creates its onboarding managed identity and policy remediation role only for tenant or management group onboarding, and only when you enable at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation. Cortex doesn't create the identity or the role for subscription onboarding or Entra ID-only onboarding.
  * **Conditional:** every other capability. Its permissions are requested only when you enable it. If you add or remove capabilities later, the requested permissions change to match.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your Azure Policy assignments don't block these permissions. Organization-level restrictions override the permissions granted at lower scopes.
* Permissions can change with each release. Cortex notifies you in the product and in the [Cloud Onboarding Template Releases](../../../../readme~k8s.md) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex release updates](../update-cloud-permissions-after-cortex-release-updates.md).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding Azure](prerequisites-for-onboarding-azure.md).
  * The permissions for an outpost. See [Microsoft Azure outpost permissions](../outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions.md).

[/only]

[only DSPM]

* Which permissions are requested depends on your onboarding scope (tenant, management group, or subscription) and the capabilities you select:
  * **Required at all scopes:** Discovery Engine. Discovery Engine provides the asset visibility that all other Cortex Data Security capabilities depend on, and you can't deselect it. Onboarding also creates a Cortex Data Security resource group and then notifies Cortex Data Security that the deployment succeeded. The resource group is `cortex-{suffix}` for subscription onboarding, and `cortex-onboarding-{suffix}` in the subscription that you choose for tenant or management group onboarding. For tenant onboarding, and for management group onboarding with an Azure Resource Manager (ARM) template, Cortex Data Security also requests Microsoft Graph application permissions. For details, see [Microsoft Graph Application (GRAPH\_API)](microsoft-azure-provider-permissions/discovery-engine/microsoft-graph-application-graph-api.md).
  * **Conditional on scope and capabilities:** Automatic subscription deployment (Azure Policy). Cortex Data Security creates its onboarding managed identity and policy remediation role only for tenant or management group onboarding, and only when you enable at least one of ADS, DSPM, Kubernetes Security, or Secret Security Posture and Correlation. Cortex Data Security doesn't create the identity or the role for subscription onboarding or Entra ID-only onboarding.
  * **Conditional:** every other capability. Its permissions are requested only when you enable it. If you add or remove capabilities later, the requested permissions change to match.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your Azure Policy assignments don't block these permissions. Organization-level restrictions override the permissions granted at lower scopes.
* Permissions can change with each release. Cortex Data Security notifies you in the product and in the [Cloud Onboarding Template Releases](../../../../readme~k8s.md) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex release updates](../../../../onboard-and-configure/csp-onboarding/update-cloud-permissions-after-cortex-release-updates.md).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding Azure](prerequisites-for-onboarding-azure.md).
  * The permissions for an outpost. See [Microsoft Azure outpost permissions](../outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions.md).

[/only]

## References

### How Cortex uses permissions

Cortex doesn't receive permissions directly. They flow through a layered trust model that the template creates:

* **Identity:** The identity that Cortex authenticates as, such as an IAM role (AWS), a service account (GCP and OCI), or a managed identity (Azure).
* **Role:** A named collection of permissions assigned to the identity.
* **Permissions:** The individual actions that the role allows.

Cortex uses these permissions to discover and inventory cloud assets, scan workloads for vulnerabilities, misconfigurations, and sensitive data, monitor audit logs and security events, and run remediation actions when you enable automation.

### Foundational and conditional permissions

Foundational permissions (Base and Discovery Engine) are always deployed. They let Cortex authenticate, inventory assets, check that granted permissions are still valid, and confirm that the connection is active.

All other permissions are conditional. Cortex requests them only for the capabilities you enable and the scope you choose. To reduce the permission footprint, enable only the capabilities you need. Each capability's permissions are independent, so disabling a capability removes the need for its permissions.

### Least privilege and its trade-offs

Cortex requests only the permissions that each enabled capability needs, and scopes each one as narrowly as possible.

Least privilege is weighed against maintenance cost, time to value, and the constraints of each CSP. Sometimes a read permission is still considered intrusive, and Cortex uses it only because Azure offers no narrower alternative.
