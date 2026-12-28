---
description: >-
  Review the IBM Cloud permissions that Cortex XDR requests for the
  CortexSmRole{SUFFIX} (Secrets Manager) role in the Base (including Discovery
  Engine) capability.
tags:
  - cortex-xdr
---

# CortexSmRole{SUFFIX} (Secrets Manager)

This custom role lets Cortex XDR list secrets and read secret policies in Secrets Manager. It can't read secret values.

| Permission                            | Purpose                                                                                                                                                                                 |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `secrets-manager.secret-policies.get` | Read Secrets Manager secret policies, such as rotation policies. Cortex XDR uses this to evaluate whether secrets rotate as your security policy requires.                              |
| `secrets-manager.secrets.list`        | List secrets and their metadata. Cortex XDR uses this to inventory secrets for security posture assessment. This action returns secret metadata only, and doesn't return secret values. |
