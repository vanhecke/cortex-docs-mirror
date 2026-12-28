---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex XDR requests
  for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
  in the Log Collection capability.
tags:
  - cortex-xdr
---

# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

**Binding scope:** The single `auditlogs_service_account` (named `crtx-al-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex XDR SaaS audit-logs collector service account.

**Purpose:** Allows the Cortex XDR SaaS audit-logs collector to create short-lived OAuth tokens for the audit-logs service account, so that the SaaS collector can pull from the Cortex XDR-owned Pub/Sub subscription without requiring a long-lived service-account key.
