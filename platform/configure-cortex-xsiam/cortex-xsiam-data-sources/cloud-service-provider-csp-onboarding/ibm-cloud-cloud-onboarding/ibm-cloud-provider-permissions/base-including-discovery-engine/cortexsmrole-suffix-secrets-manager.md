# CortexSmRole{SUFFIX} (Secrets Manager)
> Review the IBM Cloud permissions that Cortex requests for the CortexSmRole{SUFFIX} (Secrets Manager) role in the Base (including Discovery Engine) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexsmrole-suffix-secrets-manager

This custom role lets Cortex list secrets and read secret policies in Secrets Manager. It can't read secret values.

| Permission | Purpose |
|---|---|
| `secrets-manager.secret-policies.get` | Read Secrets Manager secret policies, such as rotation policies. Cortex uses this to evaluate whether secrets rotate as your security policy requires. |
| `secrets-manager.secrets.list` | List secrets and their metadata. Cortex uses this to inventory secrets for security posture assessment. This action returns secret metadata only, and doesn't return secret values. |
