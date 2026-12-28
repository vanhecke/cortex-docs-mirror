---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Cloud requests
  for the roles/pubsub.publisher (Built-in role, managed by GCP) in the Log
  Collection capability.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# roles/pubsub.publisher (Built-in role, managed by GCP)

Grants permission to publish messages to the Cortex Cloud audit logs Pub/Sub topic. Cortex Cloud assigns this built-in role to the Cloud Logging sink writer identity so that audit log entries are forwarded to the dedicated Pub/Sub topic for ingestion. Access is scoped to the specific topic created during onboarding.
