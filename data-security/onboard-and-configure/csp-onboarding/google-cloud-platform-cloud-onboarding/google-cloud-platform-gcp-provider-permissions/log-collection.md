---
description: >-
  Review the Google Cloud Platform (GCP) Log Collection permissions that Cortex
  Data Security requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-data-security
---

# Log Collection permissions

These permissions allow Cortex Data Security to ingest Google Cloud audit logs for threat detection and investigation. The roles below are Google-managed built-in roles.

The following table lists the roles and policies that Cortex Data Security uses for Log Collection:

| Role or policy                                                                                                                                           | Description                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](log-collection/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | (Built-in role, managed by GCP) |
| [roles/pubsub.publisher (Built-in role, managed by GCP)](log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp)                             | (Built-in role, managed by GCP) |
| [roles/pubsub.subscriber (Built-in role, managed by GCP)](log-collection/roles-pubsub-subscriber-built-in-role-managed-by-gcp)                           | (Built-in role, managed by GCP) |
