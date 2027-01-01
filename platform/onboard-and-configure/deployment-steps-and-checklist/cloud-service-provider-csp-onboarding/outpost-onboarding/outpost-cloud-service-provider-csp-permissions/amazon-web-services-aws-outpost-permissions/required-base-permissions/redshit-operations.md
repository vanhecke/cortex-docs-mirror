# Redshift scanning policy (redshit-operations)
> Review the AWS base permissions that Cortex uses to scan Amazon Redshift data in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/redshit-operations, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/redshit-operations

Customer-managed policy that lets Cortex scan Amazon Redshift data. Cortex restores the data to a temporary Redshift Serverless workgroup in the outpost account and scans it there.

Created: For every outpost.
Attached to: The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation).
Assignment scope: Outpost account only.
Used by: Cortex, to set up Amazon Redshift scans.

**`redshit-operations` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `ec2:DescribeAvailabilityZones` | List availability zones. This permission enables Cortex to determine the optimal location for deploying scanner resources, ensuring high availability and compliance with regional data residency requirements. | All resources |
| `kms:CreateGrant` | Create a KMS grant. Required so Redshift Serverless (DSPM) can use the relevant KMS key on Cortex's behalf during data classification scans. | KMS keys, only through Redshift Serverless |
| `kms:Decrypt` | Decrypt KMS-encrypted data during scanning. | KMS keys, only through Redshift Serverless |
| `kms:DescribeKey` | Retrieve metadata about a KMS key. Used to validate key configuration before decrypting Redshift (DSPM) data or customer data accessed by the DSPM scanner. | KMS keys, only through Redshift Serverless |
