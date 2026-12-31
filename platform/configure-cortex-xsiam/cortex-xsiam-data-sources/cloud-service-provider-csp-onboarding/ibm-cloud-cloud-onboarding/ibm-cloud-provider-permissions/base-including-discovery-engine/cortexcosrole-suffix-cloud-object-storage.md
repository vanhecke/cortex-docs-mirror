# CortexCosRole{SUFFIX} (Cloud Object Storage)
> Review the IBM Cloud permissions that Cortex requests for the CortexCosRole{SUFFIX} (Cloud Object Storage) role in the Base (including Discovery Engine) capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-provider-permissions/base-including-discovery-engine/cortexcosrole-suffix-cloud-object-storage

This custom role lets Cortex read the security configuration of Cloud Object Storage buckets. It can't read or change the objects stored in your buckets.

| Permission | Purpose |
|---|---|
| `cloud-object-storage.bucket.list_bucket_crn` | List bucket CRNs. Cortex uses this to inventory Cloud Object Storage buckets for asset discovery. |
| `cloud-object-storage.bucket.get_firewall` | Read bucket firewall rules. Cortex uses this to assess network access restrictions on buckets. |
| `cloud-object-storage.bucket.get_activity_tracking` | Read bucket activity tracking configuration. Cortex uses this to verify that bucket access is logged for auditing. |
| `cloud-object-storage.bucket.get_metrics_monitoring` | Read bucket metrics monitoring configuration. Cortex uses this to verify observability of bucket usage. |
| `cloud-object-storage.bucket.get_protection_management` | Read bucket protection management settings, such as retention and immutability. Cortex uses this to assess data protection. |
| `cloud-object-storage.bucket.get_versioning` | Read bucket versioning status. Cortex uses this to assess data protection and recoverability. |
