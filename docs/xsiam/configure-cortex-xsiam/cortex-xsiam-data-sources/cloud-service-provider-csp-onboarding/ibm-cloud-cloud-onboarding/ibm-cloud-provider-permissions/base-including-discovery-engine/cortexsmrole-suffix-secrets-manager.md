# CortexSmRole{SUFFIX} (Secrets Manager)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions > Base (including Discovery Engine) permissions > CortexSmRole{SUFFIX} (Secrets Manager)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud permissions that Cortex XSIAM requests for the CortexSmRole{SUFFIX} (Secrets Manager) role in the Base (including Discovery Engine) capability.

This custom role lets Cortex XSIAM list secrets and read secret policies in Secrets Manager. It can't read secret values.

| Permission | Purpose |
| --- | --- |
| `secrets-manager.secret-policies.get` | Read Secrets Manager secret policies, such as rotation policies. Cortex XSIAM uses this to evaluate whether secrets rotate as your security policy requires. |
| `secrets-manager.secrets.list` | List secrets and their metadata. Cortex XSIAM uses this to inventory secrets for security posture assessment. This action returns secret metadata only, and doesn't return secret values. |
