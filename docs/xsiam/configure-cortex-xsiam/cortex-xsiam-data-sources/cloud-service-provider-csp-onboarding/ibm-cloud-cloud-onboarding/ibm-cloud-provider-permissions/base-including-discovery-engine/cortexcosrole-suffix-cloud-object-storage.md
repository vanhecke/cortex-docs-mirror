# CortexCosRole{SUFFIX} (Cloud Object Storage)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > IBM Cloud cloud onboarding > IBM Cloud provider permissions > Base (including Discovery Engine) permissions > CortexCosRole{SUFFIX} (Cloud Object Storage)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-ingestion, onboarding
Summary: Review the IBM Cloud permissions that Cortex XSIAM requests for the CortexCosRole{SUFFIX} (Cloud Object Storage) role in the Base (including Discovery Engine) capability.

This custom role lets Cortex XSIAM read the security configuration of Cloud Object Storage buckets. It can't read or change the objects stored in your buckets.

| Permission | Purpose |
| --- | --- |
| `cloud-object-storage.bucket.list_bucket_crn` | List bucket CRNs. Cortex XSIAM uses this to inventory Cloud Object Storage buckets for asset discovery. |
| `cloud-object-storage.bucket.get_firewall` | Read bucket firewall rules. Cortex XSIAM uses this to assess network access restrictions on buckets. |
| `cloud-object-storage.bucket.get_activity_tracking` | Read bucket activity tracking configuration. Cortex XSIAM uses this to verify that bucket access is logged for auditing. |
| `cloud-object-storage.bucket.get_metrics_monitoring` | Read bucket metrics monitoring configuration. Cortex XSIAM uses this to verify observability of bucket usage. |
| `cloud-object-storage.bucket.get_protection_management` | Read bucket protection management settings, such as retention and immutability. Cortex XSIAM uses this to assess data protection. |
| `cloud-object-storage.bucket.get_versioning` | Read bucket versioning status. Cortex XSIAM uses this to assess data protection and recoverability. |
