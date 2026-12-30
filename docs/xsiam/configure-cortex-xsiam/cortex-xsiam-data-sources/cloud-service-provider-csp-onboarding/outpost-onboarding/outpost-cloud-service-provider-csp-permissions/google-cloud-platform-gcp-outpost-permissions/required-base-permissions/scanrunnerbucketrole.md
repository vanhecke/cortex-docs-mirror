# scanRunnerBucketRole

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Outpost Cloud Service Provider (CSP) permissions > Google Cloud Platform (GCP) outpost permissions > Required base permissions > scanRunnerBucketRole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Google Cloud Platform (GCP) outpost permissions that Cortex XSIAM requests for the scanRunnerBucketRole role in the Required base permissions module.

The following GCP permissions are granted by the `scanRunnerBucketRole` role.

| Permission | Description |
| --- | --- |
| `storage.objects.create` | Create or upload objects. This allows the scanner to write scan results, logs, or other artifacts to the designated communication or customer-data buckets. |
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
| `storage.objects.list` | List objects. This allows the DSPM service to list objects written by GCP managed services to the customer-data bucket, facilitating data discovery. |
