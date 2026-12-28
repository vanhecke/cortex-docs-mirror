---
description: >-
  Review the Google Cloud Platform (GCP) Discovery Engine permissions that
  Cortex Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Discovery Engine permissions

These permissions grant read-only access across Google Cloud services, enabling Cortex Cloud to build a comprehensive inventory of your GCP assets, configurations, and security posture. They are bundled into a single custom role, `CortexPlatformCloudViewer`, created during onboarding in your Google Cloud environment, together with some Google-managed built-in roles.

The following table lists the roles and policies that Cortex Cloud uses for Discovery Engine:

| Role or policy                                                                                                                                             | Description                                                                                                                                                                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [CortexPlatformCloudViewer](discovery-engine/cortexplatformcloudviewer)                                                                                    | Each permission in this role applies only to the Google Cloud resource type named in it.                                                                                                                                                      |
| [roles/viewer (Built-in role, managed by GCP)](discovery-engine/roles-viewer-built-in-role-managed-by-gcp)                                                 | Grants Cortex Cloud broad read-only access across all Google Cloud services, used to build a comprehensive inventory of resources within the onboarded scope.                                                                                 |
| [roles/cloudfunctions.viewer (Built-in role, managed by GCP)](discovery-engine/roles-cloudfunctions-viewer-built-in-role-managed-by-gcp)                   | Grants Cortex Cloud read access to the configuration and metadata of Cloud Functions, used for inventory collection and security posture assessment of serverless functions.                                                                  |
| [roles/container.clusterViewer (Built-in role, managed by GCP)](discovery-engine/roles-container-clusterviewer-built-in-role-managed-by-gcp)               | Grants Cortex Cloud read access to the configuration and status of Google Kubernetes Engine (GKE) clusters, used to assess the security posture of Kubernetes environments.                                                                   |
| [roles/firebaserules.viewer (Built-in role, managed by GCP)](discovery-engine/roles-firebaserules-viewer-built-in-role-managed-by-gcp)                     | Grants Cortex Cloud read access to the configuration and contents of Firebase Security Rules, used to evaluate the security of Firebase database access controls.                                                                             |
| [roles/iam.organizationRoleViewer (Built-in role, managed by GCP)](discovery-engine/roles-iam-organizationroleviewer-built-in-role-managed-by-gcp)         | Grants Cortex Cloud read access to organization-level role definitions so it can analyze custom roles defined at the organization level for security risks.                                                                                   |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](discovery-engine/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | Allows the Cortex Cloud outpost service account to create short-lived OAuth tokens for the platform service account, so that the outpost can perform delegated Discovery Engine API calls without requiring a long-lived service-account key. |
| [roles/resourcemanager.folderViewer (Built-in role, managed by GCP)](discovery-engine/roles-resourcemanager-folderviewer-built-in-role-managed-by-gcp)     | Grants Cortex Cloud read access to folder metadata and hierarchy so it can map the folder structure and identify resources within folders.                                                                                                    |
| [roles/storage.objectViewer (Built-in role, managed by GCP)](discovery-engine/roles-storage-objectviewer-built-in-role-managed-by-gcp)                     | Grants Cortex Cloud read access to the data and metadata of objects in Cloud Storage buckets, allowing it to inventory stored files and assess their content without modification capabilities.                                               |
