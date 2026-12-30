---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Cloud
  requests for the roles/secretmanager.secretAccessor role in the Registry
  module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# roles/secretmanager.secretAccessor

The following GCP permissions are granted by the `roles/secretmanager.secretAccessor` role.

| Permission                           | Description                                                                                                                                                                                                                              |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/secretmanager.secretAccessor` | Read secret values from Secret Manager. This permission allows the DSPM scanner or container registry scanner to retrieve credentials needed to access Cloud SQL databases, customer container registries, or other protected resources. |
