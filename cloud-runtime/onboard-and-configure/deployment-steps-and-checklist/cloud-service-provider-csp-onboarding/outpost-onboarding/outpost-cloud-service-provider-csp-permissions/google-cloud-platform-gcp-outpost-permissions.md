---
description: >-
  Review the Google Cloud Platform (GCP) permissions that a Cortex Cloud outpost
  needs, organized by module and role.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Google Cloud Platform (GCP) outpost permissions

When you create a GCP outpost, the onboarding wizard generates a Terraform template. When you deploy it, the template creates the service accounts, custom roles, and role assignments that the outpost needs. You don't need to create or assign the permissions yourself. Review them to confirm that they meet your organization's security requirements.

## GCP outpost permissions by module

Each module page lists its roles, and each role page lists its permissions and their purpose. The following table lists the modules:

| Module                                                                                               | Description                                                                              |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [Required base permissions](google-cloud-platform-gcp-outpost-permissions/required-base-permissions) | Create and delete the temporary scanner and proxy VMs, and exchange scan data with them. |
| [Data Security Posture Management (DSPM)](google-cloud-platform-gcp-outpost-permissions/dspm)        | Manage the temporary databases, encryption keys, and credentials that a DSPM scan needs. |
| [Registry](google-cloud-platform-gcp-outpost-permissions/registry)                                   | Manage and read registry credentials for container image scans.                          |

## How GCP outpost permissions are assigned

Take the following into consideration when you review the permissions:

* Every outpost gets the permissions for all modules, whichever security capabilities you select. Only the **Outpost networking** option and proxy authentication change the permissions.
* A role can appear in more than one module. Each module page lists only the permissions that the module uses.
* The role assignments cover only the outpost project, or a single resource in it, such as a bucket or a service account. The exception is the permissions for the projects that you monitor.
