# IBM Cloud provider permissions

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: List of IBM Cloud roles, access policies, and permissions that Cortex XSIAM requests during onboarding to enable continuous monitoring of your IBM Cloud account.

When you onboard an IBM Cloud account, the onboarding wizard generates an authentication template. When you deploy it, the template creates the service ID, access policies, and custom roles that Cortex XSIAM needs for the capabilities you selected. You don't need to create or assign the permissions for the access policies and roles yourself. Review them only to confirm that they meet your organization's security requirements, and then deploy with confidence.

Each capability page lists its identities, access policies, and custom roles, with the IBM Cloud actions that Cortex XSIAM requests and their purpose.

| Capability | Description |
| --- | --- |
| [Base (including Discovery Engine)](ibm-cloud-provider-permissions/base-including-discovery-engine.md) | Mandatory. Base and Discovery Engine permissions are the access policies required to onboard your IBM Cloud account to Cortex XSIAM. |

**Capabilities not currently supported**

The following Cortex XSIAM capabilities aren't currently supported for IBM Cloud onboarding. Cortex XSIAM requests no permissions for these capabilities:

* Agentless disk scanning (ADS)
* Data security posture management (DSPM)
* Audit logs and flow logs (log collection)
* Registry scanning
* Serverless scanning
* Automation (auto-remediation)

If these capabilities become available for IBM Cloud in a future release, the additional roles and access policies will be documented in dedicated sections of this page.

> **Warning:** **Important:** Don't remove or change the permissions that the template creates. Each capability needs all of its permissions. If one is missing, the capability stops working, and the problem might not appear until later, for example during a compliance check. In the **Security Capabilities** section of the cloud instance, the **Permissions** status changes to **Warning**, and the **Missing Permissions** tab lists what's missing.

Take the following into consideration:

* Onboarding is at account scope. A single Terraform template creates a read-only service ID, assigns it built-in and custom roles through access policies, and creates an API key for it.
* Base (including Discovery Engine) is mandatory and always deployed. No other capabilities are currently supported for IBM Cloud.
* Make sure that your organization-level policies don't block these permissions. Organization-level restrictions override the permissions granted in the account.
* Permissions can change with each release. Cortex XSIAM notifies you in the product and in the Cloud Onboarding Template Releases release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex XSIAM release updates](../update-cloud-permissions-after-cortex-release-updates.md).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding IBM Cloud](prerequisites-for-onboarding-ibm-cloud.md).

## References

### How Cortex XSIAM uses permissions

Cortex XSIAM doesn't receive permissions directly. They flow through a layered trust model that the template creates:

* **Identity:** The identity that Cortex XSIAM authenticates as, such as an IAM role (AWS), a service account (GCP and OCI), or a managed identity (Azure).
* **Role:** A named collection of permissions assigned to the identity.
* **Permissions:** The individual actions that the role allows.

Cortex XSIAM uses these permissions to discover and inventory cloud assets, scan workloads for vulnerabilities, misconfigurations, and sensitive data, monitor audit logs and security events, and run remediation actions when you enable automation.

### Foundational and conditional permissions

Foundational permissions (Base, including Discovery Engine) are always deployed. They let Cortex XSIAM authenticate, inventory assets, check that granted permissions are still valid, and confirm that the connection is active.

Conditional capabilities aren't currently supported for IBM Cloud, so Cortex XSIAM requests only the foundational permissions.

### Least privilege and its trade-offs

Cortex XSIAM requests only the permissions that each enabled capability needs, and scopes each one as narrowly as possible.

Least privilege is weighed against maintenance cost, time to value, and the constraints of each CSP. Sometimes a read permission is still considered intrusive, and Cortex XSIAM uses it only because IBM Cloud offers no narrower alternative.
