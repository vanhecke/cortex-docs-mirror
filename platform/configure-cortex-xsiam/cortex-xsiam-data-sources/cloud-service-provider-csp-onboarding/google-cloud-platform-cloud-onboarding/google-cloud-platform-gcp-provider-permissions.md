# Google Cloud Platform (GCP) provider permissions
> List of Google Cloud Platform (GCP) permissions for use during Cortex onboarding to enable continuous monitoring in your cloud environment.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions

When you onboard a GCP organization, folder, or project, the onboarding wizard generates an authentication template. When you deploy it, the template creates the service accounts, roles, and role bindings that Cortex needs for the capabilities you selected. You don't need to create or assign the permissions for the roles yourself. Review them only to confirm that they meet your organization's security requirements, and then deploy with confidence.

**Note:**
**Note:** If you onboard manually instead of with the template, you must create these roles yourself. See the [GCP manual onboarding guide](../../../../readme~k8s.md).

Each capability page lists its roles, and each role page lists its permissions and their purpose.

| Capability | Description |
|---|---|
| [Discovery Engine](google-cloud-platform-gcp-provider-permissions/discovery-engine.md) | Mandatory. These permissions grant read-only access across Google Cloud services, enabling Cortex to build a comprehensive inventory of your GCP assets, configurations, and security posture. |
| [Log Collection](google-cloud-platform-gcp-provider-permissions/log-collection.md) | Conditional. These permissions allow Cortex to ingest Google Cloud audit logs for threat detection and investigation. |
| [Agentless Disk Scanning](google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning.md) | Conditional. These permissions allow Cortex to perform agentless vulnerability scanning of GCP Compute Engine disks without ever accessing the live instance or the data on it. |
| [Serverless Scan](google-cloud-platform-gcp-provider-permissions/serverless-scan.md) | Conditional. These permissions allow Cortex to perform vulnerability and code scanning of GCP serverless workloads by reading Cloud Function metadata, downloading function source code, and retrieving the corresponding deployment objects from Cloud Storage. |
| [Registry Scan](google-cloud-platform-gcp-provider-permissions/registry-scan.md) | Conditional. These permissions allow Cortex to perform vulnerability scanning of container images stored in Google Artifact Registry (GAR) by pulling images for analysis without modifying the registry or its contents. |
| [DSPM](google-cloud-platform-gcp-provider-permissions/dspm.md) | Conditional. These permissions allow Cortex to discover and classify data stored in BigQuery, Bigtable, Cloud SQL, and Cloud Storage by reading table data, creating temporary backups, and downloading artifacts from Artifact Registry. |
| [Kubernetes Security](google-cloud-platform-gcp-provider-permissions/kubernetes-security.md) | Conditional. Cortex onboarding provisions read-only Kubernetes roles that let Cortex assess the posture of your managed Kubernetes clusters. |
| [Automations](google-cloud-platform-gcp-provider-permissions/automations.md) | Conditional. These permissions enable Cortex to execute remediation and response actions across GCP services, including Compute Engine, Cloud Storage, GKE, Cloud Identity, and Cloud Asset Inventory. |
| [Outpost Scanner](google-cloud-platform-gcp-provider-permissions/outpost-scanner.md) | Conditional. These permissions provide the Outpost Scanner with foundational, read-only access to your GCP environment. |

**Warning:**
**Important:** Don't remove or change the permissions that the template creates. Each capability needs all of its permissions. If one is missing, the capability stops working, and the problem might not appear until later, for example during a compliance check. In the **Security Capabilities** section of the cloud instance, the **Permissions** status changes to **Warning**, and the **Missing Permissions** tab lists what's missing.

Take the following into consideration:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* Discovery Engine is mandatory and always deployed. Every other capability is deployed only when you enable it. Outpost Scanner is deployed when you enable Registry Scan, DSPM, or Serverless Scan.
* Each role is bound at the scope you choose during onboarding (organization, folder, or project), with some exceptions. See Role binding exceptions.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your Organization Policies don't block these permissions. Organization-level restrictions override the permissions granted at lower scopes.
* Permissions can change with each release. Cortex notifies you in the product and in the [Cloud Onboarding Template Releases](../../../../readme~k8s.md) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex release updates](../update-cloud-permissions-after-cortex-release-updates.md).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding GCP](prerequisites-for-onboarding-gcp.md).
  * The permissions for an outpost. See [GCP outpost permissions](../outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions.md).

[/only]

[only DSPM]

* Discovery Engine is mandatory and always deployed. Every other capability is deployed only when you enable it. Outpost Scanner is deployed when you enable Registry Scan, DSPM, or Serverless Scan.
* Each role is bound at the scope you choose during onboarding (organization, folder, or project), with some exceptions. See Role binding exceptions.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your Organization Policies don't block these permissions. Organization-level restrictions override the permissions granted at lower scopes.
* Permissions can change with each release. Cortex Data Security notifies you in the product and in the [Cloud Onboarding Template Releases](../../../../readme~k8s.md) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex release updates](../../../../onboard-and-configure/csp-onboarding/update-cloud-permissions-after-cortex-release-updates.md).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding GCP](prerequisites-for-onboarding-gcp.md).
  * The permissions for an outpost. See [GCP outpost permissions](../outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions.md).

[/only]

## References

### How Cortex uses permissions

Cortex doesn't receive permissions directly. They flow through a layered trust model that the template creates:

* **Identity:** The identity that Cortex authenticates as, such as an IAM role (AWS), a service account (GCP and OCI), or a managed identity (Azure).
* **Role:** A named collection of permissions assigned to the identity.
* **Permissions:** The individual actions that the role allows.

Cortex uses these permissions to discover and inventory cloud assets, scan workloads for vulnerabilities, misconfigurations, and sensitive data, monitor audit logs and security events, and run remediation actions when you enable automation.

### Foundational and conditional permissions

Foundational permissions (Discovery Engine) are always deployed. They let Cortex authenticate, inventory assets, check that granted permissions are still valid, and confirm that the connection is active.

All other permissions are conditional. Cortex requests them only for the capabilities you enable and the scope you choose. To reduce the permission footprint, enable only the capabilities you need. Each capability's permissions are independent, so disabling a capability removes the need for its permissions.

### Least privilege and its trade-offs

Cortex requests only the permissions that each enabled capability needs, and scopes each one as narrowly as possible.

Least privilege is weighed against maintenance cost, time to value, and the constraints of each CSP. Sometimes a read permission is still considered intrusive, and Cortex uses it only because GCP offers no narrower alternative.

### Role binding exceptions

Each role is bound at the scope you configure during onboarding (organization, folder, or project), with the following exceptions:

1. The audit-log Pub/Sub publisher and subscriber roles (`roles/pubsub.publisher`, `roles/pubsub.subscriber`) are bound only to the single Pub/Sub topic and subscription Cortex creates in the host project, not at the onboarding scope.
2. The `roles/iam.serviceAccountTokenCreator` impersonation grants are bound on individual Cortex service-account resources (one binding per SA, not at the onboarding scope).
3. For folder (`ACCOUNT_GROUP`) onboardings only, the `roles/iam.organizationRoleViewer` built-in role is bound at the organization level so that Cortex can read organization-level custom-role definitions.
4. The `ADSConnectorRole` and `ADSOutpostRole` permissions for agentless disk scanning are further restricted by an IAM condition that limits their effect to Compute Engine snapshots and disks whose names start with `cortex-scan-`. The condition applies regardless of whether the binding resource itself is at project, folder, or organization level. The `ADSScannedAssetsRole` binding has no condition, because it targets the source disk you scan.
