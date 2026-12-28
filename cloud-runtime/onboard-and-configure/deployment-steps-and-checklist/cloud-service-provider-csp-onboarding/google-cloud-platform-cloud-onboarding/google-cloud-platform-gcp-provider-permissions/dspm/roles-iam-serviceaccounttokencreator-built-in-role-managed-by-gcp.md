---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Cloud requests
  for the roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)
  in the DSPM capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)

**Binding scope:** The single `outpost_scanner_service_account` (named `ctsc-<resource_suffix>` in the host project). The binding is created as a Terraform `google_service_account_iam_member` resource and is **not** propagated to the organization, folder, or project.

**Grantee:** The Cortex Cloud DSPM scanner service account.

**Purpose:** Allows the Cortex Cloud DSPM scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the DSPM scanner can perform Bigtable row reads and other data-classification operations via the `OutpostDSPMScannerConnectorRole` without requiring a long-lived service-account key.
