# Amazon Web Services (AWS) outpost permissions
> Review the Amazon Web Services (AWS) permissions that a Cortex outpost needs, organized by module and policy.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions

When you create an AWS outpost, the onboarding wizard generates a CloudFormation or Terraform template. When you deploy it, the template creates the IAM roles and policies that the outpost needs. You don't need to create or attach the permissions yourself. Review them to confirm that they meet your organization's security requirements.

## AWS outpost permissions by module

Each module page lists its policies, and each policy page lists its permissions, their purpose, and their scope. The following table lists the modules:

| Module | Description |
|---|---|
| [Required base permissions](amazon-web-services-aws-outpost-permissions/required-base-permissions.md) | Create, network, and delete the temporary scanner and proxy VMs, and exchange scan data with them. |
| [Agentless Disk Scanning (ADS)](amazon-web-services-aws-outpost-permissions/ads.md) | Create, attach, and delete the temporary volumes that ADS scans. |
| [Data Security Posture Management (DSPM)](amazon-web-services-aws-outpost-permissions/dspm.md) | Manage the temporary volumes, Amazon Redshift resources, and identity tokens that a DSPM scan needs. |

## How AWS outpost permissions are assigned

Take the following into consideration when you review the permissions:

* Every outpost gets the permissions for all modules, whichever security capabilities you select. Only the **Outpost networking** option and proxy authentication change the permissions.
* A policy can appear in more than one module. Each module page lists only the permissions that the module uses.
* The policies cover resources in the outpost account. The exceptions are the permissions to assume roles and use encryption keys in the AWS accounts that you monitor.
* Most permissions that change or delete resources apply only to resources that have the `managed_by: paloaltonetworks` tag.
