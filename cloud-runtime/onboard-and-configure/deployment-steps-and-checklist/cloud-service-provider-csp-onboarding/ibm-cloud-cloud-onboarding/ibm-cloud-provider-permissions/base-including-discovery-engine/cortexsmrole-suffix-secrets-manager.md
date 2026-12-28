---
description: >-
  Review the IBM Cloud permissions that Cortex Cloud requests for the
  CortexSmRole{SUFFIX} (Secrets Manager) role in the Base (including Discovery
  Engine) capability.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# CortexSmRole{SUFFIX} (Secrets Manager)

This custom role lets Cortex Cloud list secrets and read secret policies in Secrets Manager. It can't read secret values.

| Permission                            | Purpose                                                                                                                                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `secrets-manager.secret-policies.get` | Read Secrets Manager secret policies, such as rotation policies. Cortex Cloud uses this to evaluate whether secrets rotate as your security policy requires.                              |
| `secrets-manager.secrets.list`        | List secrets and their metadata. Cortex Cloud uses this to inventory secrets for security posture assessment. This action returns secret metadata only, and doesn't return secret values. |
