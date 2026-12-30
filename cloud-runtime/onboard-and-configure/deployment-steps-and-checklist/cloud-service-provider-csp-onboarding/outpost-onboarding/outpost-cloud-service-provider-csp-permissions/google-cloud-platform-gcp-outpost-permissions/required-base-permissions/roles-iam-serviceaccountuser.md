---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Cloud
  requests for the roles/iam.serviceAccountUser role in the Required base
  permissions module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# roles/iam.serviceAccountUser

The following GCP permissions are granted by the `roles/iam.serviceAccountUser` role.

| Permission                     | Description                                                                                                                                                                                                                         |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/iam.serviceAccountUser` | Act as a service account. This permission enables Cortex to launch Compute instances with specific service account identities, such as the scan runner or proxy, ensuring they have the precise permissions needed for their tasks. |
