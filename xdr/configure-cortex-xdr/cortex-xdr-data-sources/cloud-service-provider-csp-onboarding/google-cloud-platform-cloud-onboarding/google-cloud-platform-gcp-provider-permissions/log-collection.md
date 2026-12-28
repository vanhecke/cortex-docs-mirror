---
description: >-
  Review the Google Cloud Platform (GCP) Log Collection permissions that Cortex
  XDR requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-xdr
---

# Log Collection permissions

These permissions allow Cortex XDR to ingest Google Cloud audit logs for threat detection and investigation. The roles below are Google-managed built-in roles.

The following table lists the roles and policies that Cortex XDR uses for Log Collection:

| Role or policy                                                                                                                                           | Description                                                                                                                                                                                                                                                   |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [roles/iam.serviceAccountTokenCreator (Built-in role, managed by GCP)](log-collection/roles-iam-serviceaccounttokencreator-built-in-role-managed-by-gcp) | Allows the Cortex XDR SaaS audit-logs collector to create short-lived OAuth tokens for the audit-logs service account, so that the SaaS collector can pull from the Cortex XDR-owned Pub/Sub subscription without requiring a long-lived service-account key. |
| [roles/pubsub.publisher (Built-in role, managed by GCP)](log-collection/roles-pubsub-publisher-built-in-role-managed-by-gcp)                             | Grants permission to publish messages to the Cortex XDR audit logs Pub/Sub topic.                                                                                                                                                                             |
| [roles/pubsub.subscriber (Built-in role, managed by GCP)](log-collection/roles-pubsub-subscriber-built-in-role-managed-by-gcp)                           | Grants Cortex XDR the ability to consume messages from a Pub/Sub subscription, enabling the Cortex XDR audit logs service account to ingest audit log messages from the specific subscription created during onboarding.                                      |
