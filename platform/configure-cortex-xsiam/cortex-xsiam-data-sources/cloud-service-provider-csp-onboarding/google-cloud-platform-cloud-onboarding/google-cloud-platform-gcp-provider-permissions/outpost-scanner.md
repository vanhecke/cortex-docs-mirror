# Outpost Scanner permissions
> Review the Google Cloud Platform (GCP) Outpost Scanner permissions that Cortex requests during cloud onboarding, organized by role and policy.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/outpost-scanner, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/outpost-scanner, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/outpost-scanner, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/outpost-scanner, data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/outpost-scanner

These permissions provide the Outpost Scanner with foundational, read-only access to your GCP environment. This enables the secure discovery and analysis of resources for Registry, DSPM, and Serverless scanning without the ability to modify your existing infrastructure.

The following table lists the roles and policies that Cortex uses for Outpost Scanner:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

| Role or policy | Description |
|---|---|
| [roles/viewer (Built-in role, managed by GCP)](outpost-scanner/roles-viewer-built-in-role-managed-by-gcp.md) | Grant read-only access to all project resources. Cortex uses this built-in role on the outpost scanner service account to discover and inventory cloud resources across the onboarded environment for security posture assessment. |

[/only]

[only DSPM]

| Role or policy | Description |
|---|---|
| [roles/viewer (Built-in role, managed by GCP)](../../../../../onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/outpost-scanner/roles-viewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |

[/only]
