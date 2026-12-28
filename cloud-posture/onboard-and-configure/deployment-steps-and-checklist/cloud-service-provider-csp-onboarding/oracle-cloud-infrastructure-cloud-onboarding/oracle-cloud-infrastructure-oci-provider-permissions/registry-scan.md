---
description: >-
  Review the Oracle Cloud Infrastructure (OCI) Registry scan permissions that
  Cortex Cloud requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Registry scan permissions

Registry scanning permissions for OCI consist of policy statements for the registry scanning dynamic group, plus base permissions that registry scanning inherits.

The following table lists the permission sets for Registry scan:

| Permission set                                                                                                     | Description                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| [Dynamic group permissions](registry-scan/dynamic-group-permissions)                                               | These policy statements grant the `registry-scan` dynamic group the access that registry scanning needs in your OCI tenancy. |
| [Inherited base permissions for registry scanning](registry-scan/inherited-base-permissions-for-registry-scanning) | These policy statements are base permissions that registry scanning inherits in your OCI tenancy.                            |
