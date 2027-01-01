# Artifact bucket read and write policy (artifact-bucket-write-access)
> Review the AWS policy that lets the Cortex DSPM scanner read and write objects in the artifact buckets of an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-write-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-write-access, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-write-access, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-write-access, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-write-access

Customer-managed policy that lets the DSPM scanner read and write objects in the outpost's artifact buckets. DSPM scans use the artifact buckets to store temporary data.

Created: For every outpost.
Attached to: The DSPM scanner role: `dspm_scanner` (Terraform) or `{name-prefix}-dspm-scanner` (CloudFormation).
Assignment scope: Outpost account only.
Used by: The DSPM scanner VMs, to read and store DSPM scan data.

**`artifact-bucket-write-access` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `s3:GetObject` | Download an object from an S3 bucket. This permission enables Cortex to retrieve configuration templates, input data, or logs from specified buckets. It is essential for the operation of the outpost and the retrieval of scan results. | Objects in the artifact buckets |
| `s3:GetObjectAttributes` | Get object attributes. This allows Cortex to retrieve system metadata and attributes for S3 objects, such as size or modification time, without downloading the entire file. This is useful for checking file status before processing. | Objects in the artifact buckets |
| `s3:PutObject` | Upload scan results / artifacts / logs / CF template to S3. | Objects in the artifact buckets |
