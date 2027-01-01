# Artifact bucket policy management (artifact-bucket-put-policy-access)
> Review the AWS policy that lets Cortex manage the bucket policies of the artifact buckets of an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-put-policy-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-put-policy-access, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-put-policy-access, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-put-policy-access, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-put-policy-access

Customer-managed policy that lets Cortex read and update the bucket policies of the outpost's artifact buckets. A bucket policy controls who can access the bucket.

Created: For every outpost.
Attached to: The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation).
Assignment scope: Outpost account only.
Used by: Cortex, to manage access to the artifact buckets for DSPM scans.

**`artifact-bucket-put-policy-access` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `s3:GetBucketPolicy` | Retrieve the bucket policy. This allows Cortex to verify the access permissions configured on the artifact bucket, ensuring that the policy allows the necessary access for the outpost and scanner roles. | Artifact buckets |
| `s3:PutBucketPolicy` | Update the bucket policy. This permission allows Cortex to apply or update the resource-based policy on the artifact bucket. This ensures that the bucket is correctly secured and that only authorized entities have access. | Artifact buckets |
