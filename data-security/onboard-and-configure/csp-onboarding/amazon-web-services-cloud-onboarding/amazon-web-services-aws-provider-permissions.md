---
description: >-
  List of Amazon Web Services (AWS) permissions for use during Cortex Data
  Security onboarding to enable continuous monitoring in your cloud environment.
tags:
  - cortex-data-security
---

# Amazon Web Services (AWS) provider permissions

When you onboard an AWS account, the onboarding wizard generates an authentication template. When you deploy it, the template creates the IAM roles and policies that Cortex Data Security needs for the capabilities you selected. You don't need to create or assign the permissions for the roles and policies yourself. Review them only to confirm that they meet your organization's security requirements, and then deploy with confidence.

{% hint style="info" %}
**Note:** If you onboard manually instead of with the template, you must create these roles and policies yourself. See the [AWS manual onboarding guide](https://app.gitbook.com/s/YOG2ZkRhgdY7TNEijOzL/).
{% endhint %}

Each capability page lists its roles, and each role page lists its permissions and their purpose.

| Capability                                                                                                                    | Description                                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Base](amazon-web-services-aws-provider-permissions/base)                                                                     | Mandatory. Base (and Discovery) permissions represent the foundational role assignments required to successfully onboard your AWS environment to Cortex Data Security.                                                  |
| [Discovery Engine](amazon-web-services-aws-provider-permissions/discovery-engine)                                             | Mandatory. The Discovery Engine permissions (and Base permissions) form the core of the visibility and asset inventory capabilities of Cortex Data Security.                                                            |
| [Log Collection](amazon-web-services-aws-provider-permissions/log-collection)                                                 | Conditional. Routes AWS CloudTrail logs to a Cortex Data Security-owned pipeline, read by Cortex Data Security via OIDC federation.                                                                                     |
| [Agentless Disk Scanning (ADS)](amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads)                     | Conditional. A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`.                                                                                                                 |
| [Registry Scan](amazon-web-services-aws-provider-permissions/registry-scan)                                                   | Conditional. Lets Cortex Data Security pull customer container images from Amazon ECR for security scanning.                                                                                                            |
| [Serverless Scan](amazon-web-services-aws-provider-permissions/serverless-scan)                                               | Conditional. Lets Cortex Data Security read AWS Lambda function code, configuration, and layer versions for security scanning.                                                                                          |
| [Data Security Posture Management (DSPM)](amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm) | Conditional. Discovers, classifies, and assesses customer data assets across S3, RDS, DynamoDB, Redshift, and EBS.                                                                                                      |
| [Kubernetes Security](amazon-web-services-aws-provider-permissions/kubernetes-security)                                       | Conditional. Installs a tightly-scoped EKS access entry on each customer EKS cluster, granting Cortex Data Security read-only Kubernetes API access (`AmazonEKSAdminViewPolicy`) for cluster posture assessment.        |
| [Automations](amazon-web-services-aws-provider-permissions/automations)                                                       | Conditional. Lets Cortex Data Security execute manual and automatic response and orchestration actions on customer AWS resources, via built-in quick actions, playbooks, and custom responses authored by the customer. |

{% hint style="warning" %}
**Important:** Don't remove or change the permissions that the template creates. Each capability needs all of its permissions. If one is missing, the capability stops working, and the problem might not appear until later, for example during a compliance check. In the **Security Capabilities** section of the cloud instance, the **Permissions** status changes to **Warning**, and the **Missing Permissions** tab lists what's missing.
{% endhint %}

Take the following into consideration:

* Base and Discovery Engine are mandatory and always deployed. Every other capability depends on these capabilities and is deployed only when you enable the capability.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your Service Control Policies (SCPs) don't block these permissions. SCPs override the permissions granted in the account.
* Permissions can change with each release. Cortex Data Security notifies you in the product and in the [Cloud Onboarding Template Releases](https://app.gitbook.com/s/O5zpvPxVdYHEZzsPwqkr/) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex release updates](../update-cloud-permissions-after-cortex-release-updates).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding AWS](prerequisites-for-onboarding-aws).
  * The permissions for an outpost. See [AWS outpost permissions](../outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions).

## References

### How Cortex Data Security uses permissions

Cortex Data Security doesn't receive permissions directly. They flow through a layered trust model that the template creates:

* **Identity:** The identity that Cortex Data Security authenticates as, such as an IAM role (AWS), a service account (GCP and OCI), or a managed identity (Azure).
* **Role:** A named collection of permissions assigned to the identity.
* **Permissions:** The individual actions that the role allows.

Cortex Data Security uses these permissions to discover and inventory cloud assets, scan workloads for vulnerabilities, misconfigurations, and sensitive data, monitor audit logs and security events, and run remediation actions when you enable automation.

### Foundational and conditional permissions

Foundational permissions (Base and Discovery Engine) are always deployed. They let Cortex Data Security authenticate, inventory assets, check that granted permissions are still valid, and confirm that the connection is active.

All other permissions are conditional. Cortex Data Security requests them only for the capabilities you enable and the scope you choose. To reduce the permission footprint, enable only the capabilities you need. Each capability's permissions are independent, so disabling a capability removes the need for its permissions.

### Least privilege and its trade-offs

Cortex Data Security requests only the permissions that each enabled capability needs, and scopes each one as narrowly as possible.

Least privilege is weighed against maintenance cost, time to value, and the constraints of each CSP. Sometimes a read permission is still considered intrusive, and Cortex Data Security uses it only because AWS offers no narrower alternative.
