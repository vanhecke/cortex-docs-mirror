# Artifact bucket list policy (artifact-bucket-list-access)
> Review the AWS policy that lets Cortex and the DSPM scanner list the objects in the artifact buckets of an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-list-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-list-access, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-list-access, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-list-access, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-list-access

Customer-managed policy that lets Cortex and the DSPM scanner list the objects in the outpost's artifact buckets. DSPM scans use the artifact buckets to store temporary data.

Created: For every outpost.
Attached to: The main outpost role and the DSPM scanner role: `gcp_saas_role` and `dspm_scanner` (Terraform), or `{name-prefix}-gcp-saas-role` and `{name-prefix}-dspm-scanner` (CloudFormation).
Assignment scope: Outpost account only.
Used by: Cortex and the DSPM scanner VMs, to find DSPM scan data.

**`artifact-bucket-list-access` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `s3:ListBucket` | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed. | Artifact buckets |
