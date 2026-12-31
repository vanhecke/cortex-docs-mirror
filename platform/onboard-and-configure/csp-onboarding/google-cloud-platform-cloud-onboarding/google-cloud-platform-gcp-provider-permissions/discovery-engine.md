# Discovery Engine permissions
> Review the Google Cloud Platform (GCP) Discovery Engine permissions that Cortex Data Security requests during cloud onboarding, organized by role and policy.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine

These permissions grant read-only access across Google Cloud services, enabling Cortex Data Security to build a comprehensive inventory of your GCP assets, configurations, and security posture. They are bundled into a single custom role, `CortexPlatformCloudViewer`, created during onboarding in your Google Cloud environment, together with some Google-managed built-in roles.

The following table lists the roles and policies that Cortex Data Security uses for Discovery Engine:

| Role or policy | Description |
|---|---|
| [CortexPlatformCloudViewer](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/cortexplatformcloudviewer.md) | Each permission in this role applies only to the Google Cloud resource type named in it. |
| [roles/viewer (Built-in role, managed by GCP)](discovery-engine/roles-viewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/cloudfunctions.viewer (Built-in role, managed by GCP)](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/roles-cloudfunctions-viewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/container.clusterViewer (Built-in role, managed by GCP)](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/roles-container-clusterviewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/firebaserules.viewer (Built-in role, managed by GCP)](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/roles-firebaserules-viewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/iam.organizationRoleViewer (Built-in role, managed by GCP)](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/roles-iam-organizationroleviewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](discovery-engine/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/resourcemanager.folderViewer (Built-in role, managed by GCP)](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/google-cloud-platform-cloud-onboarding/google-cloud-platform-gcp-provider-permissions/discovery-engine/roles-resourcemanager-folderviewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
| [roles/storage.objectViewer (Built-in role, managed by GCP)](discovery-engine/roles-storage-objectviewer-built-in-role-managed-by-gcp.md) | (Built-in role, managed by GCP) |
