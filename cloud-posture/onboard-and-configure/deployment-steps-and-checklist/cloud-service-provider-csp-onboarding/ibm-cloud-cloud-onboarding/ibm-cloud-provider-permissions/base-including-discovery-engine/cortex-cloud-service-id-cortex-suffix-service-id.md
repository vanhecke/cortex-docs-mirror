---
description: >-
  Review the IBM Cloud permissions that Cortex Cloud requests for the Cortex
  Cloud service ID (cortex-{suffix}-service-id) in the Base (including Discovery
  Engine) capability.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Cortex Cloud service ID (cortex-{suffix}-service-id)

This IBM Cloud service ID is the identity that Cortex Cloud authenticates as. Cortex Cloud uses an API key for the service ID, which it stores encrypted. The service ID has only Viewer and Reader roles and read-only custom roles. It has no permission to create, change, or delete your resources.

|                   |                                                                                                                                                                             |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when      | Account onboarding only.                                                                                                                                                    |
| Assigned to       | Cortex Cloud, through the service ID API key that you provide when you manually connect the cloud instance.                                                                 |
| Assignment scope  | IBM Cloud account.                                                                                                                                                          |
| Used by           | Cortex Cloud asset discovery to read resource and account configuration.                                                                                                    |
| Regional scope    | All supported IBM Cloud regions for resource discovery. Global for account-level resources.                                                                                 |
| Resources created | Service ID, API key (`cortex-{suffix}-api-key`, plus `cortex-{suffix}-api-key-2` after the first rotation), custom roles, access policies, and user tags on the service ID. |
