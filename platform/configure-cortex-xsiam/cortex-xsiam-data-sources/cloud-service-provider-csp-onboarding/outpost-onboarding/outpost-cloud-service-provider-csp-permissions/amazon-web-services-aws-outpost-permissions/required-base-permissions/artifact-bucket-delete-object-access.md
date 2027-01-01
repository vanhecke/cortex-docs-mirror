# Artifact bucket delete policy (artifact-bucket-delete-object-access)
> Review the AWS policy that lets Cortex delete objects from the artifact buckets of an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-delete-object-access, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-delete-object-access, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-delete-object-access, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-delete-object-access, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/required-base-permissions/artifact-bucket-delete-object-access

Customer-managed policy that lets Cortex delete objects from the outpost's artifact buckets. DSPM scans use the artifact buckets to store temporary data.

Created: For every outpost.
Attached to: The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation).
Assignment scope: Outpost account only.
Used by: Cortex, to remove DSPM scan data that is no longer needed.

**`artifact-bucket-delete-object-access` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `s3:DeleteObject` | Delete an object from an S3 bucket. This permission allows Cortex to remove temporary artifacts, logs, or results stored in the artifact bucket after they have been processed, ensuring storage hygiene. | Objects in the artifact buckets |
