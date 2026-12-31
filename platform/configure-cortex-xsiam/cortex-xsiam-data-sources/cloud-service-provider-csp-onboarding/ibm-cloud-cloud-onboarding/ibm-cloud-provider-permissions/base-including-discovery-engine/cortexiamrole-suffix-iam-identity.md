# CortexIamRole{SUFFIX} (IAM Identity)
> Review the IBM Cloud permissions that Cortex requests for the CortexIamRole{SUFFIX} (IAM Identity) role in the Base (including Discovery Engine) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity

This custom role lets Cortex read account activity reports, MFA settings, and service ID details.

| Permission | Purpose |
|---|---|
| `iam-identity.report.create` | Generate an IAM Identity activity report for the account. Cortex uses the report for account configuration assessment. Generating a report doesn't change any identity, key, or access policy in your account. |
| `iam-identity.report.get` | Read IAM Identity activity reports. Cortex uses this to retrieve the reports that it generates. |
| `iam-identity.mfa-status.get` | Read the MFA settings of users in the account. Cortex uses this for account configuration assessment. |
| `iam-identity.serviceid.get` | Read service ID details. Cortex uses this for asset inventory. |
