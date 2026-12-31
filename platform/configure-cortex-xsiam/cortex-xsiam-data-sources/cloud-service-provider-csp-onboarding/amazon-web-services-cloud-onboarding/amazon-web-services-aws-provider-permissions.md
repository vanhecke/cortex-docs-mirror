# Amazon Web Services (AWS) provider permissions
> List of Amazon Web Services (AWS) permissions for use during Cortex onboarding to enable continuous monitoring in your cloud environment.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions, data-security-documentation/onboard-and-configure/csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions

When you onboard an AWS account, the onboarding wizard generates an authentication template. When you deploy it, the template creates the IAM roles and policies that Cortex needs for the capabilities you selected. You don't need to create or assign the permissions for the roles and policies yourself. Review them only to confirm that they meet your organization's security requirements, and then deploy with confidence.

**Note:**
**Note:** If you onboard manually instead of with the template, you must create these roles and policies yourself. See the [AWS manual onboarding guide](../../../../readme~k8s.md).

Each capability page lists its roles, and each role page lists its permissions and their purpose.

| Capability | Description |
|---|---|
| [Base](amazon-web-services-aws-provider-permissions/base.md) | Mandatory. Base (and Discovery) permissions represent the foundational role assignments required to successfully onboard your AWS environment to Cortex. |
| [Discovery Engine](amazon-web-services-aws-provider-permissions/discovery-engine.md) | Mandatory. The Discovery Engine permissions (and Base permissions) form the core of the visibility and asset inventory capabilities of Cortex. |
| [Log Collection](amazon-web-services-aws-provider-permissions/log-collection.md) | Conditional. Routes AWS CloudTrail logs to a Cortex-owned pipeline, read by Cortex via OIDC federation. |
| [Agentless Disk Scanning (ADS)](amazon-web-services-aws-provider-permissions/agentless-disk-scanning-ads.md) | Conditional. A customer-managed policy that ADS attaches to the Base capability's `CortexPlatformRole`. |
| [Registry Scan](amazon-web-services-aws-provider-permissions/registry-scan.md) | Conditional. Lets Cortex pull customer container images from Amazon ECR for security scanning. |
| [Serverless Scan](amazon-web-services-aws-provider-permissions/serverless-scan.md) | Conditional. Lets Cortex read AWS Lambda function code, configuration, and layer versions for security scanning. |
| [Data Security Posture Management (DSPM)](amazon-web-services-aws-provider-permissions/data-security-posture-management-dspm.md) | Conditional. Discovers, classifies, and assesses customer data assets across S3, RDS, DynamoDB, Redshift, and EBS. |
| [Kubernetes Security](amazon-web-services-aws-provider-permissions/kubernetes-security.md) | Conditional. Installs a tightly-scoped EKS access entry on each customer EKS cluster, granting Cortex read-only Kubernetes API access (`AmazonEKSAdminViewPolicy`) for cluster posture assessment. |
| [Automations](amazon-web-services-aws-provider-permissions/automations.md) | Conditional. Lets Cortex execute manual and automatic response and orchestration actions on customer AWS resources, via built-in quick actions, playbooks, and custom responses authored by the customer. |

**Warning:**
**Important:** Don't remove or change the permissions that the template creates. Each capability needs all of its permissions. If one is missing, the capability stops working, and the problem might not appear until later, for example during a compliance check. In the **Security Capabilities** section of the cloud instance, the **Permissions** status changes to **Warning**, and the **Missing Permissions** tab lists what's missing.

Take the following into consideration:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* Base and Discovery Engine are mandatory and always deployed. Every other capability depends on these capabilities and is deployed only when you enable the capability.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your Service Control Policies (SCPs) don't block these permissions. SCPs override the permissions granted in the account.
* Permissions can change with each release. Cortex notifies you in the product and in the [Cloud Onboarding Template Releases](../../../../readme~k8s.md) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex release updates](../update-cloud-permissions-after-cortex-release-updates.md).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding AWS](prerequisites-for-onboarding-aws.md).
  * The permissions for an outpost. See [AWS outpost permissions](../outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions.md).

[/only]

[only DSPM]

* Base and Discovery Engine are mandatory and always deployed. Every other capability depends on these capabilities and is deployed only when you enable the capability.
* A permission can appear in more than one capability. Its purpose can differ in each.
* Make sure that your Service Control Policies (SCPs) don't block these permissions. SCPs override the permissions granted in the account.
* Permissions can change with each release. Cortex Data Security notifies you in the product and in the [Cloud Onboarding Template Releases](../../../../readme~k8s.md) release notes. To apply new permissions, download the updated template and redeploy it. See [Update cloud permissions after Cortex release updates](../../../../onboard-and-configure/csp-onboarding/update-cloud-permissions-after-cortex-release-updates.md).
* This topic doesn't cover the following permissions:
  * The administrator permissions needed to run the onboarding wizard. See [Prerequisites for onboarding AWS](prerequisites-for-onboarding-aws.md).
  * The permissions for an outpost. See [AWS outpost permissions](../outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions.md).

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

Least privilege is weighed against maintenance cost, time to value, and the constraints of each CSP. Sometimes a read permission is still considered intrusive, and Cortex uses it only because AWS offers no narrower alternative.
