---
description: >-
  Review the Google Cloud Platform (GCP) Registry Scan permissions that Cortex
  Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Registry Scan permissions

These permissions allow Cortex Cloud to perform vulnerability scanning of container images stored in Google Artifact Registry (GAR) by pulling images for analysis without modifying the registry or its contents. They are bundled into a custom role, `OutpostRegistryScannerConnectorRole`, created during onboarding in your Google Cloud environment.

The following table lists the roles and policies that Cortex Cloud uses for Registry Scan:

| Role or policy                                                                                                                                          | Description                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [OutpostRegistryScannerConnectorRole](registry-scan/outpostregistryscannerconnectorrole)                                                                | This role contains a single permission, which applies only to Artifact Registry repositories within that scope.                                                                                                                                                                        |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](registry-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | Allows the Cortex Cloud registry scanner to create short-lived OAuth tokens for the outpost scanner service account, so that the scanner can pull Artifact Registry container images via the `OutpostRegistryScannerConnectorRole` without requiring a long-lived service-account key. |
