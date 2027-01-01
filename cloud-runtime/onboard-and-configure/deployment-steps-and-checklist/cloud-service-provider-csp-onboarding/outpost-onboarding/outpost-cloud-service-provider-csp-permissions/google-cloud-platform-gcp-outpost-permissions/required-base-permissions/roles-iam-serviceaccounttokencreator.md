---
description: >-
  Review the Google Cloud role that Cortex Cloud uses to get short-lived
  credentials for an outpost.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Service Account Token Creator (roles/iam.serviceAccountTokenCreator)

Google Cloud predefined role that lets Cortex Cloud get short-lived credentials for the `cortex-engine` service account in the outpost. Cortex Cloud also uses the role to create signed URLs for the communication buckets.

|                  |                                                                               |
| ---------------- | ----------------------------------------------------------------------------- |
| Created          | For every outpost.                                                            |
| Assigned to      | The Cortex Cloud CTS service account and the `cortex-engine` service account. |
| Assignment scope | The `cortex-engine` service account only.                                     |
| Used by          | Cortex Cloud, to access the outpost and create signed URLs.                   |

**`roles/iam.serviceAccountTokenCreator` permissions:**

| Permission                             | Purpose                                                                                                                                                                                                                         |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/iam.serviceAccountTokenCreator` | Create OAuth2 access tokens or OpenID Connect ID tokens. This allows the CTS service account to impersonate the Cortex Engine service account, facilitating the secure trust chain between the Cortex Platform and the Outpost. |
