---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Cloud requests
  for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
  in the Discovery Engine capability.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

**Binding scope:** The single `cortex_service_account` (Cortex Cloud platform service account, named `crtx-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex Cloud outpost service account.

**Purpose:** Allows the Cortex Cloud outpost service account to create short-lived OAuth tokens for the platform service account, so that the outpost can perform delegated Discovery Engine API calls without requiring a long-lived service-account key.
