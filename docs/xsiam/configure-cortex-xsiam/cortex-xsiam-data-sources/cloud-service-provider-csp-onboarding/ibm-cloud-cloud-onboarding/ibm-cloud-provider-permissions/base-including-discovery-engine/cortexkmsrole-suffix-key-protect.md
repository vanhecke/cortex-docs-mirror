# CortexKmsRole{SUFFIX} (Key Protect)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions > Base (including Discovery Engine) permissions > CortexKmsRole{SUFFIX} (Key Protect)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexkmsrole-suffix-key-protect
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud permissions that Cortex XSIAM requests for the CortexKmsRole{SUFFIX} (Key Protect) role in the Base (including Discovery Engine) capability.

This custom role lets Cortex XSIAM read key management policies and governance configuration in Key Protect. It can't read, use, or change your keys.

| Permission | Purpose |
| --- | --- |
| `kms.instancepolicies.read` | Read Key Protect instance policies. Cortex XSIAM uses this to assess key management controls, such as dual authorization and allowed networks, at the instance level. |
| `kms.policies.read` | Read Key Protect key policies, such as rotation policies. Cortex XSIAM uses this to verify that keys rotate as your encryption governance requires. |
| `kms.governance.configread` | Read Key Protect governance configuration. Cortex XSIAM uses this to verify key management controls across the instance. |
