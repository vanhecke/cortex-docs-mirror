---
description: >-
  Review the Google Cloud Platform (GCP) Discovery Engine permissions that
  Cortex Data Security requests during cloud onboarding, organized by role and
  policy.
tags:
  - cortex-data-security
---

# Discovery Engine permissions

These permissions grant read-only access across Google Cloud services, enabling Cortex Data Security to build a comprehensive inventory of your GCP assets, configurations, and security posture. They are bundled into a single custom role, `CortexPlatformCloudViewer`, created during onboarding in your Google Cloud environment, together with some Google-managed built-in roles.

The following table lists the roles and policies that Cortex Data Security uses for Discovery Engine:

| Role or policy                                                                                                                                             | Description                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [CortexPlatformCloudViewer](discovery-engine/cortexplatformcloudviewer)                                                                                    | Each permission in this role applies only to the Google Cloud resource type named in it. |
| [roles/viewer (Built-in role, managed by GCP)](discovery-engine/roles-viewer-built-in-role-managed-by-gcp)                                                 | (Built-in role, managed by GCP)                                                          |
| [roles/cloudfunctions.viewer (Built-in role, managed by GCP)](discovery-engine/roles-cloudfunctions-viewer-built-in-role-managed-by-gcp)                   | (Built-in role, managed by GCP)                                                          |
| [roles/container.clusterViewer (Built-in role, managed by GCP)](discovery-engine/roles-container-clusterviewer-built-in-role-managed-by-gcp)               | (Built-in role, managed by GCP)                                                          |
| [roles/firebaserules.viewer (Built-in role, managed by GCP)](discovery-engine/roles-firebaserules-viewer-built-in-role-managed-by-gcp)                     | (Built-in role, managed by GCP)                                                          |
| [roles/iam.organizationRoleViewer (Built-in role, managed by GCP)](discovery-engine/roles-iam-organizationroleviewer-built-in-role-managed-by-gcp)         | (Built-in role, managed by GCP)                                                          |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](discovery-engine/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | (Built-in role, managed by GCP)                                                          |
| [roles/resourcemanager.folderViewer (Built-in role, managed by GCP)](discovery-engine/roles-resourcemanager-folderviewer-built-in-role-managed-by-gcp)     | (Built-in role, managed by GCP)                                                          |
| [roles/storage.objectViewer (Built-in role, managed by GCP)](discovery-engine/roles-storage-objectviewer-built-in-role-managed-by-gcp)                     | (Built-in role, managed by GCP)                                                          |
