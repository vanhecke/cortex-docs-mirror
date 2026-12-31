# CortexKmsRole{SUFFIX} (Key Protect)
> Review the IBM Cloud permissions that Cortex requests for the CortexKmsRole{SUFFIX} (Key Protect) role in the Base (including Discovery Engine) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect

This custom role lets Cortex read key management policies and governance configuration in Key Protect. It can't read, use, or change your keys.

| Permission | Purpose |
|---|---|
| `kms.instancepolicies.read` | Read Key Protect instance policies. Cortex uses this to assess key management controls, such as dual authorization and allowed networks, at the instance level. |
| `kms.policies.read` | Read Key Protect key policies, such as rotation policies. Cortex uses this to verify that keys rotate as your encryption governance requires. |
| `kms.governance.configread` | Read Key Protect governance configuration. Cortex uses this to verify key management controls across the instance. |
