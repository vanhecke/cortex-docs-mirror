# redshit-operations
> Review the Amazon Web Services (AWS) outpost permissions that Cortex requests for the redshit-operations policy in the Required base permissions module.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/redshit-operations, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/redshit-operations

The following AWS permissions are granted by the `redshit-operations` policy.

| Permission | Scope | Used By IAM Roles | Description |
|---|---|---|---|
| `ec2:DescribeAvailabilityZones` | `*` | `gcp_saas_role` | List availability zones. This permission enables Cortex to determine the optimal location for deploying scanner resources, ensuring high availability and compliance with regional data residency requirements. |
| `kms:CreateGrant` | Keys accessed via the `redshift-serverless` service. | `gcp_saas_role` | Create a KMS grant. Required so Redshift Serverless (DSPM) can use the relevant KMS key on Cortex's behalf during data classification scans. |
| `kms:Decrypt` | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Decrypt KMS-encrypted data during scanning. |
| `kms:DescribeKey` | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Retrieve metadata about a KMS key. Used to validate key configuration before decrypting Redshift (DSPM) data or customer data accessed by the DSPM scanner. |
