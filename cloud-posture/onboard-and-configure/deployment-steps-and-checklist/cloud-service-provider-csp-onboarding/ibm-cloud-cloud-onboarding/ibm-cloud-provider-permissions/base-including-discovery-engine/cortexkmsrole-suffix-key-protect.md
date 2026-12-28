---
description: >-
  Review the IBM Cloud permissions that Cortex Cloud requests for the
  CortexKmsRole{SUFFIX} (Key Protect) role in the Base (including Discovery
  Engine) capability.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# CortexKmsRole{SUFFIX} (Key Protect)

This custom role lets Cortex Cloud read key management policies and governance configuration in Key Protect. It can't read, use, or change your keys.

| Permission                  | Purpose                                                                                                                                                               |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kms.instancepolicies.read` | Read Key Protect instance policies. Cortex Cloud uses this to assess key management controls, such as dual authorization and allowed networks, at the instance level. |
| `kms.policies.read`         | Read Key Protect key policies, such as rotation policies. Cortex Cloud uses this to verify that keys rotate as your encryption governance requires.                   |
| `kms.governance.configread` | Read Key Protect governance configuration. Cortex Cloud uses this to verify key management controls across the instance.                                              |
