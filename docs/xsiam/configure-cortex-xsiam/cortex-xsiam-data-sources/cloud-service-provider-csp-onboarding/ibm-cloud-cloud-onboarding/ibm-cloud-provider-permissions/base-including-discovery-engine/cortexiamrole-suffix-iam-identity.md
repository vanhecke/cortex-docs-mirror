# CortexIamRole{SUFFIX} (IAM Identity)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions > Base (including Discovery Engine) permissions > CortexIamRole{SUFFIX} (IAM Identity)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexiamrole-suffix-iam-identity
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud permissions that Cortex XSIAM requests for the CortexIamRole{SUFFIX} (IAM Identity) role in the Base (including Discovery Engine) capability.

This custom role lets Cortex XSIAM read account activity reports, MFA settings, and service ID details.

| Permission | Purpose |
| --- | --- |
| `iam-identity.report.create` | Generate an IAM Identity activity report for the account. Cortex XSIAM uses the report for account configuration assessment. Generating a report doesn't change any identity, key, or access policy in your account. |
| `iam-identity.report.get` | Read IAM Identity activity reports. Cortex XSIAM uses this to retrieve the reports that it generates. |
| `iam-identity.mfa-status.get` | Read the MFA settings of users in the account. Cortex XSIAM uses this for account configuration assessment. |
| `iam-identity.serviceid.get` | Read service ID details. Cortex XSIAM uses this for asset inventory. |
