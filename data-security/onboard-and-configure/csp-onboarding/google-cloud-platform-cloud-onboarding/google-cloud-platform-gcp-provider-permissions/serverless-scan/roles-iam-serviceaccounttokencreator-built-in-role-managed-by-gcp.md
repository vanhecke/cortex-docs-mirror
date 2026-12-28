---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Data Security
  requests for the roles/iam.serviceAccountTokenCreator (Built-in role, managed
  by GCP) in the Serverless Scan capability.
tags:
  - cortex-data-security
---

# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

(Built-in role, managed by GCP)

**Binding scope:** The single `outpost_scanner_service_account` (named `ctsc-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex Data Security serverless scanner service account.

**Purpose:** Allows the Cortex Data Security serverless scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can perform Cloud Functions source-code reads via the `OutpostServerlessScannerConnectorRole` without requiring a long-lived service-account key.
