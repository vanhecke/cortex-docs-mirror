# ADSOutpostRole
> Review the Google Cloud Platform (GCP) permissions that Cortex requests for the ADSOutpostRole role in the Agentless Disk Scanning capability.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsoutpostrole, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsoutpostrole, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsoutpostrole, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsoutpostrole, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/agentless-disk-scanning/adsoutpostrole

The following table lists the permissions in the `ADSOutpostRole` role and their purposes:

| Permission | Purpose |
|---|---|
| compute.snapshots.useReadOnly | Attach a snapshot to a scanner VM in read-only mode. This permission allows the Outpost service account to inspect snapshot contents for security analysis without modifying the original data. |
