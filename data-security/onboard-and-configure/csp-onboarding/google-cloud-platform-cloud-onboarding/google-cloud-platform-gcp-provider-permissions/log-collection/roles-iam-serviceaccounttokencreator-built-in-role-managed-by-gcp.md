---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Data Security
  requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed
  by GCP) in the Log Collection capability.
tags:
  - cortex-data-security
---

# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

(Built-in role, managed by GCP)

**Binding scope:** The single `auditlogs_service_account` (named `crtx-al-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex Data Security SaaS audit-logs collector service account.

**Purpose:** Allows the Cortex Data Security SaaS audit-logs collector to create short-lived OAuth tokens for the audit-logs service account, so that the SaaS collector can pull from the Cortex Data Security-owned Pub/Sub subscription without requiring a long-lived service-account key.
