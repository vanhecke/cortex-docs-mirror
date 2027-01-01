# Service Networking Service Agent (roles/servicenetworking.serviceAgent)
> Review the Google Cloud role that sets up private connections for DSPM scans in a Cortex outpost.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-servicenetworking-serviceagent, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-servicenetworking-serviceagent, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-servicenetworking-serviceagent, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-servicenetworking-serviceagent, data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/google-cloud-platform-gcp-outpost-permissions/dspm/roles-servicenetworking-serviceagent

Google Cloud predefined role that lets the Service Networking service set up private connections in the outpost project. DSPM uses the private connections to reach Cloud SQL instances.

Created: For every outpost.
Assigned to: The Service Networking service agent of the outpost project, which Google Cloud manages.
Assignment scope: Outpost project only.
Used by: Google Cloud, to set up private connections for DSPM scans.

**`roles/servicenetworking.serviceAgent` permissions:**

| Permission | Purpose |
|---|---|
| `roles/servicenetworking.serviceAgent` | Manage private service networking connections. This is required to establish Private Service Access, enabling DSPM to connect securely to Cloud SQL instances. |
