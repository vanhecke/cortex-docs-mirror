# Scan runner bucket role (scanRunnerBucketRole_{suffix})
> Review the Google Cloud permissions that Cortex and the outpost scanners use to exchange scan data through a storage bucket.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/scanrunnerbucketrole

Custom IAM role that lets Cortex and the scanner VMs exchange scan data through the outpost's communication bucket. The scanner VMs don't connect to Cortex directly. They write their results to the bucket, and Cortex collects the results from it.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`), the scanner service accounts (`scan-runner`, `dspm-scan-runner`, `registry-scan-runner`, and `scanner-of-runner`), and the proxy service account (`outpost-proxy`).
Assignment scope: The outpost's communication bucket only. The proxy service account can access only objects under `output/logs/`.
Used by: Cortex and the scanner VMs, to exchange scan data. The proxy VM, to write its logs.

**Note:**
**Note:** If **Outpost networking** is set to **Egress routing off**, the outpost has no proxy VM, so the template doesn't create the `outpost-proxy` service account.

**`scanRunnerBucketRole_{suffix}` permissions:**

| Permission | Purpose |
|---|---|
| `storage.objects.create` | Create or upload objects. This allows the scanner to write scan results, logs, or other artifacts to the designated communication or customer-data buckets. |
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
| `storage.objects.list` | List objects. This allows the DSPM service to list objects written by GCP managed services to the customer-data bucket, facilitating data discovery. |
