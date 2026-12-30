---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Data
  Security requests for the roles/iam.serviceAccountTokenCreator role in the
  Required base permissions module.
tags:
  - cortex-data-security
---

# roles/iam.serviceAccountTokenCreator

The following GCP permissions are granted by the `roles/iam.serviceAccountTokenCreator` role.

| Permission                             | Description                                                                                                                                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/iam.serviceAccountTokenCreator` | Create OAuth2 access tokens or OpenID Connect ID tokens. This allows the CTS service account to impersonate the Cortex Engine service account, facilitating the secure trust chain between the Cortex Platform and the Outpost. |
