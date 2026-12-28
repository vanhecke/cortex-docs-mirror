---
description: >-
  List of Oracle Cloud Infrastructure provider permissions for use during Cortex
  Cloud onboarding to enable continuous monitoring in your cloud environment.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Oracle Cloud Infrastructure (OCI) provider permissions

When you onboard an OCI tenancy, the onboarding wizard generates an authentication template. When you deploy it, the template creates the IAM policies that Cortex Cloud needs for the capabilities you selected. You don't need to create or assign the permissions for the policies yourself. Review them only to confirm that they meet your organization's security requirements, and then deploy with confidence.

Each capability page lists the permissions and policy statements that Cortex Cloud requests.

| Capability                                                                                                        | Description                                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Discovery Engine](oracle-cloud-infrastructure-oci-provider-permissions/discovery-engine)                         | Mandatory. "Discovery Engine" read only access. Grants read-only access to OCI tenancy and resources.                                                                                        |
| [Agentless Disk Scanning (ADS)](oracle-cloud-infrastructure-oci-provider-permissions/agentless-disk-scanning-ads) | Conditional. Agentless disk scanning (ADS) permissions are policy statements that admit the `CortexOutpostGroup` group of the `CortexOutpost` tenancy to your OCI tenancy for disk scanning. |
| [Registry Scan](oracle-cloud-infrastructure-oci-provider-permissions/registry-scan)                               | Conditional. Registry scanning permissions for OCI consist of policy statements for the registry scanning dynamic group, plus base permissions that registry scanning inherits.              |

{% hint style="warning" %}
**Important:** Don't remove or change the permissions that the template creates. Each capability needs all of its permissions. If one is missing, the capability stops working, and the problem might not appear until later, for example during a compliance check. In the **Security Capabilities** section of the cloud instance, the **Permissions** status changes to **Warning**, and the **Missing Permissions** tab lists what's missing.
{% endhint %}

Take the following into consideration:

* Discovery Engine is mandatory and always deployed. Every other capability is deployed only when you enable it.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your organization-level policies don't block these permissions. Organization-level restrictions override the permissions granted in the tenancy.
* Permissions can change with each release. Cortex Cloud notifies you in the product and in the [Cloud Onboarding Template Releases](https://app.gitbook.com/s/O5zpvPxVdYHEZzsPwqkr/) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex Cloud release updates](../update-cloud-permissions-after-cortex-release-updates).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding OCI](prerequisites-for-onboarding-oci).

## References

### How Cortex Cloud uses permissions

Cortex Cloud doesn't receive permissions directly. They flow through a layered trust model that the template creates:

* **Identity:** The identity that Cortex Cloud authenticates as, such as an IAM role (AWS), a service account (GCP and OCI), or a managed identity (Azure).
* **Role:** A named collection of permissions assigned to the identity.
* **Permissions:** The individual actions that the role allows.

Cortex Cloud uses these permissions to discover and inventory cloud assets, scan workloads for vulnerabilities, misconfigurations, and sensitive data, monitor audit logs and security events, and run remediation actions when you enable automation.

### Foundational and conditional permissions

Foundational permissions (Discovery Engine) are always deployed. They let Cortex Cloud authenticate, inventory assets, check that granted permissions are still valid, and confirm that the connection is active.

All other permissions are conditional. Cortex Cloud requests them only for the capabilities you enable and the scope you choose. To reduce the permission footprint, enable only the capabilities you need. Each capability's permissions are independent, so disabling a capability removes the need for its permissions.

### Least privilege and its trade-offs

Cortex Cloud requests only the permissions that each enabled capability needs, and scopes each one as narrowly as possible.

Least privilege is weighed against maintenance cost, time to value, and the constraints of each CSP. Sometimes a read permission is still considered intrusive, and Cortex Cloud uses it only because OCI offers no narrower alternative.
