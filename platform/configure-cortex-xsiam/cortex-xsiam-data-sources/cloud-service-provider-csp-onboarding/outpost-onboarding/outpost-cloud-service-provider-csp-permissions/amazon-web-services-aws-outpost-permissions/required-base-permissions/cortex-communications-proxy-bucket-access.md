# Proxy VM bucket access policy (cortex-communications-proxy-bucket-access)
> Review the AWS permissions that the Cortex outpost proxy VM needs to write its logs to the communication buckets.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cortex-communications-proxy-bucket-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cortex-communications-proxy-bucket-access, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cortex-communications-proxy-bucket-access, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cortex-communications-proxy-bucket-access, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/cortex-communications-proxy-bucket-access

Customer-managed policy that lets the proxy VM write its logs to the outpost's communication buckets. It covers only buckets in the outpost account.

Created: For every outpost, unless **Outpost networking** is set to **Egress routing off**.
Attached to: The proxy VM role: `proxy_vm` (Terraform) or `{name-prefix}-proxy-vm` (CloudFormation).
Assignment scope: Outpost account only.
Used by: The proxy VM, to write its logs.

**Note:**
**Note:** If **Outpost networking** is set to **Custom**, the CloudFormation template creates this policy but not the proxy VM role, so the policy isn't attached to any role.

**`cortex-communications-proxy-bucket-access` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `s3:GetObject` | Download an object from an S3 bucket. This permission enables Cortex to retrieve configuration templates, input data, or logs from specified buckets. It is essential for the operation of the outpost and the retrieval of scan results. | Objects under `output/logs/` in the communication buckets |
| `s3:GetObjectAttributes` | Get object attributes. This allows Cortex to retrieve system metadata and attributes for S3 objects, such as size or modification time, without downloading the entire file. This is useful for checking file status before processing. | Objects under `output/logs/` in the communication buckets |
| `s3:ListBucket` | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed. | Communication buckets |
| `s3:PutObject` | Upload scan results / artifacts / logs / CF template to S3. | Objects under `output/logs/` in the communication buckets |
