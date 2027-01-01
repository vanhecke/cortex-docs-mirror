# Compute Admin (roles/compute.admin)
> Review the Google Cloud role that Cortex uses to manage scanner and proxy VMs in an outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-compute-admin, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-compute-admin, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-compute-admin, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-compute-admin, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/required-base-permissions/roles-compute-admin

Google Cloud predefined role that lets Cortex create, manage, and delete the temporary VMs, disks, and snapshots for scans. The role covers only the outpost project.

Created: For every outpost.
Assigned to: The Cortex service account (`cortex-engine`).
Assignment scope: Outpost project only.
Used by: Cortex, to manage scanner and proxy VMs.

**`roles/compute.admin` permissions:**

| Permission | Purpose |
|---|---|
| `roles/compute.admin` | Grant full administrative control over Compute Engine resources. This allows the outpost to dynamically provision, manage, and delete Virtual Machines, disks, and networks required for scanning operations, ensuring resources are only running when needed. |
