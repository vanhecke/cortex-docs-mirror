# Serverless permissions
> Review the Microsoft Azure permissions that Cortex uses for serverless scans in an outpost, organized by role.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/serverless, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/serverless, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/serverless, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/serverless, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/serverless

Serverless permissions let the outpost scan your serverless functions. The scanner stores the scan results in the outpost, and Cortex collects them from there.

The following table lists the roles that serverless scanning uses:

| Role or policy | Description | Created |
|---|---|---|
| [Storage Blob Data Contributor (Built-in role)](serverless/storage-blob-data-contributor.md) | Lets the serverless scanner read scan input and write scan results. Can read and write blobs only in the outpost's communication containers. | For every outpost |
