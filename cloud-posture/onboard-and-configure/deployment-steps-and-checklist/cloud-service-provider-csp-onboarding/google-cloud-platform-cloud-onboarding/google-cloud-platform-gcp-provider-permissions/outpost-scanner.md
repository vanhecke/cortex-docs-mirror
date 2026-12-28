---
description: >-
  Review the Google Cloud Platform (GCP) Outpost Scanner permissions that Cortex
  Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Outpost Scanner permissions

These permissions provide the Outpost Scanner with foundational, read-only access to your GCP environment. This enables the secure discovery and analysis of resources for Registry, DSPM, and Serverless scanning without the ability to modify your existing infrastructure.

The following table lists the roles and policies that Cortex Cloud uses for Outpost Scanner:

| Role or policy                                                                                            | Description                                                                                                                                                                                                                              |
| --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [roles/viewer (Built-in role, managed by GCP)](outpost-scanner/roles-viewer-built-in-role-managed-by-gcp) | Grant read-only access to all project resources. Cortex Cloud uses this built-in role on the outpost scanner service account to discover and inventory cloud resources across the onboarded environment for security posture assessment. |
