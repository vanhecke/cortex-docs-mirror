---
description: >-
  List of Alibaba Cloud permissions for use during Cortex Cloud onboarding to
  enable continuous monitoring in your cloud environment.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Alibaba Cloud provider permissions

When you onboard an Alibaba Cloud account, the onboarding wizard generates an authentication template. When you deploy it, the template creates the RAM role and policies that Cortex Cloud needs for the capabilities you selected. You don't need to create or assign the permissions for the role and policies yourself. Review them only to confirm that they meet your organization's security requirements, and then deploy with confidence.

Each capability page lists its roles, and each role page lists its permissions and their purpose.

| Capability                                                                                              | Description                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Base (Including Discovery Engine)](alibaba-cloud-provider-permissions/base-including-discovery-engine) | Mandatory. Base and Discovery Engine permissions represent the foundational role and policy assignments required to successfully onboard your Alibaba Cloud account to Cortex Cloud. |
| [Agentless disk scanning](alibaba-cloud-provider-permissions/agentless-disk-scanning)                   | Conditional. Agentless disk scanning detects vulnerabilities, malware, and secrets on ECS instance disks and custom images without installing an agent.                              |

<details>

<summary>Capabilities not currently supported</summary>

The following Cortex Cloud capabilities are not currently supported for Alibaba Cloud onboarding. No permissions for these capabilities are requested:

* Data Security Posture Management (DSPM)
* Audit Logs (log collection)
* Registry Scanning
* Serverless Scanning
* Automations (auto-remediation)

If and when these capabilities become available for Alibaba Cloud, additional RAM roles and policies will be provisioned and documented in dedicated sections of this page, following the same per-capability structure used for other cloud providers.

<br>

</details>

{% hint style="warning" %}
**Important:** Don't remove or change the permissions that the template creates. Each capability needs all of its permissions. If one is missing, the capability stops working, and the problem might not appear until later, for example during a compliance check. In the **Security Capabilities** section of the cloud instance, the **Permissions** status changes to **Warning**, and the **Missing Permissions** tab lists what's missing.
{% endhint %}

Take the following into consideration:

* Onboarding is at account scope. A single Terraform template creates a RAM role, a custom RAM policy, and a role-policy attachment, and trusts an existing OIDC identity provider for Workload Identity Federation (WIF).
* Base (including Discovery Engine) is mandatory and always deployed. Agentless disk scanning is deployed only when you enable it.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your organization-level policies don't block these permissions. Organization-level restrictions override the permissions granted in the account.
* Permissions can change with each release. Cortex Cloud notifies you in the product and in the [Cloud Onboarding Template Releases](https://app.gitbook.com/s/O5zpvPxVdYHEZzsPwqkr/) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex Cloud release updates](../update-cloud-permissions-after-cortex-release-updates).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding Alibaba Cloud](prerequisites-for-onboarding-alibaba-cloud).

## References

### How Cortex Cloud uses permissions

Cortex Cloud doesn't receive permissions directly. They flow through a layered trust model that the template creates:

* **Identity:** The identity that Cortex Cloud authenticates as, such as an IAM role (AWS), a service account (GCP and OCI), or a managed identity (Azure).
* **Role:** A named collection of permissions assigned to the identity.
* **Permissions:** The individual actions that the role allows.

Cortex Cloud uses these permissions to discover and inventory cloud assets, scan workloads for vulnerabilities, misconfigurations, and sensitive data, monitor audit logs and security events, and run remediation actions when you enable automation.

### Foundational and conditional permissions

Foundational permissions (Base, including Discovery Engine) are always deployed. They let Cortex Cloud authenticate, inventory assets, check that granted permissions are still valid, and confirm that the connection is active.

All other permissions are conditional. Cortex Cloud requests them only for the capabilities you enable and the scope you choose. To reduce the permission footprint, enable only the capabilities you need. Each capability's permissions are independent, so disabling a capability removes the need for its permissions.

### Least privilege and its trade-offs

Cortex Cloud requests only the permissions that each enabled capability needs, and scopes each one as narrowly as possible.

Least privilege is weighed against maintenance cost, time to value, and the constraints of each CSP. Sometimes a read permission is still considered intrusive, and Cortex Cloud uses it only because Alibaba Cloud offers no narrower alternative.
