# Outbound identity federation policy (allow_outbound_federation_policy)
> Review the AWS policy that lets the Cortex DSPM scanner request identity tokens.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy

Customer-managed policy that lets the DSPM scanner request short-lived identity tokens from AWS. The scanner exchanges a token for access to a database service, so that no long-lived credentials are needed.

Created: For every outpost.
Attached to: The DSPM scanner role: `dspm_scanner` (Terraform) or `{name-prefix}-dspm-scanner` (CloudFormation).
Assignment scope: Outpost account.
Used by: The DSPM scanner VMs, to authenticate to the database services that they scan.

**`allow_outbound_federation_policy` permissions:**

| Permission | Purpose | Scope |
|---|---|---|
| `sts:GetWebIdentityToken` | Retrieve web outbound identity token for token exchange in DBaaS like Databricks and MongoDB Atlas. | Tokens for audiences that match `*.dspm.cortex.local`, valid for up to one hour |
