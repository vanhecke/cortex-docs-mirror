# Redshift scanning policy, CloudFormation only (redshit-operations)
> Review the additional Amazon Redshift permissions that Cortex uses in outposts that you deployed with an earlier CloudFormation template.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations-cloudformation-only, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations-cloudformation-only, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations-cloudformation-only, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations-cloudformation-only, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/redshit-operations-cloudformation-only

Additional Amazon Redshift Data API permissions that let Cortex run and track SQL statements for scans. They apply only to outposts that you deployed with an earlier CloudFormation template.

Created: For outposts that you deployed with an earlier CloudFormation template. The current template doesn't include these permissions.
Attached to: The main outpost role: `gcp_saas_role`.
Assignment scope: Outpost account only.
Used by: Cortex, to run Amazon Redshift scans.

**`redshit-operations` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `redshift-data:BatchExecuteStatement` | Execute a batch of SQL statements. This allows Cortex to run multiple queries simultaneously against a Redshift cluster, improving the efficiency of data classification and discovery tasks. | All resources |
| `redshift-data:CancelStatement` | Cancel a SQL statement. This permission enables Cortex to stop a long-running or erroneous query, preventing unnecessary resource consumption on the Redshift cluster. | All resources |
| `redshift-data:Describe*` | Describe SQL execution status. This provides detailed information about the state of a running or completed query, allowing Cortex to track progress and troubleshoot any issues with data retrieval. | All resources |
| `redshift-data:List*` | List SQL statements. This provides a history of queries executed against the cluster, helping Cortex verify that its operations were submitted and processed correctly. | All resources |
