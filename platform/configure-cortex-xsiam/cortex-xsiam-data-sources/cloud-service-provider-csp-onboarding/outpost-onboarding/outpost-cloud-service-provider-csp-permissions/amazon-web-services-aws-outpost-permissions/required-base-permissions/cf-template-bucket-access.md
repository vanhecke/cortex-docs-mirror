# CloudFormation template bucket policy (cf-template-bucket-access)
> Review the AWS policy that lets Cortex read and write CloudFormation templates in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cf-template-bucket-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cf-template-bucket-access, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cf-template-bucket-access, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cf-template-bucket-access, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cf-template-bucket-access

Customer-managed policy that lets Cortex read and write objects in the outpost's CloudFormation template bucket. The policy covers only this bucket.

Created: For every outpost.
Attached to: The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation).
Assignment scope: Outpost account only.
Used by: Cortex, to store and read CloudFormation templates.

**`cf-template-bucket-access` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `s3:GetObject` | Download an object from an S3 bucket. This permission enables Cortex to retrieve configuration templates, input data, or logs from specified buckets. It is essential for the operation of the outpost and the retrieval of scan results. | Objects in the CloudFormation template bucket |
| `s3:ListBucket` | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed. | CloudFormation template bucket |
| `s3:PutObject` | Upload scan results / artifacts / logs / CF template to S3. | Objects in the CloudFormation template bucket |
