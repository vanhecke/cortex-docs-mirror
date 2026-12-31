# allow_outbound_federation_policy
> Review the Amazon Web Services (AWS) outpost permissions that Cortex requests for the allow_outbound_federation_policy policy in the DSPM module.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/amazon-web-services-aws-outpost-permissions/dspm/allow-outbound-federation-policy

The following AWS permissions are granted by the `allow_outbound_federation_policy` policy.

| Permission | Scope | Used By IAM Roles | Description |
|---|---|---|---|
| `sts:GetWebIdentityToken` | Resource belongs to Web Outbound Identity enbled in outpost for DBaaS DSPM | `dspm_scanner` | Retrieve web outbound identity token for token exchange in DBaaS like Databricks and MongoDB Atlas. |
