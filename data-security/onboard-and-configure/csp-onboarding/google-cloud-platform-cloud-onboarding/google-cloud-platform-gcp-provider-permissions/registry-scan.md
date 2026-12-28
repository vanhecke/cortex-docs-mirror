---
description: >-
  Review the Google Cloud Platform (GCP) Registry Scan permissions that Cortex
  Data Security requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-data-security
---

# Registry Scan permissions

These permissions allow Cortex Data Security to perform vulnerability scanning of container images stored in Google Artifact Registry (GAR) by pulling images for analysis without modifying the registry or its contents. They are bundled into a custom role, `OutpostRegistryScannerConnectorRole`, created during onboarding in your Google Cloud environment.

The following table lists the roles and policies that Cortex Data Security uses for Registry Scan:

| Role or policy                                                                                                                                          | Description                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| [OutpostRegistryScannerConnectorRole](registry-scan/outpostregistryscannerconnectorrole)                                                                | This role contains a single permission, which applies only to Artifact Registry repositories within that scope. |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](registry-scan/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | (Built-in role, managed by GCP)                                                                                 |
