---
description: >-
  Review the Alibaba Cloud permissions that Cortex Cloud requests for the
  Encrypted snapshot sharing role (AliyunECSShareEncryptSnapshotDefaultRole) in
  the Agentless disk scanning capability.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Encrypted snapshot sharing role (AliyunECSShareEncryptSnapshotDefaultRole)

This Alibaba Cloud default service role lets the ECS service in the Cortex Cloud scanning account use the encrypted snapshots that you share with it. If the role already exists in your account, Cortex Cloud adds the Cortex Cloud scanning account's ECS service to the role's trust policy and keeps your existing configuration.

|                   |                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| Created when      | Account onboarding, when you enable agentless disk scanning and the role doesn't already exist.           |
| Assigned to       | The ECS service of the Cortex Cloud scanning account (`<scanning-account-id>@ecs.aliyuncs.com`).          |
| Assignment scope  | Alibaba Cloud account.                                                                                    |
| Used by           | The ECS service of the Cortex Cloud scanning account, to decrypt the shared snapshots during the scan.    |
| Regional scope    | Global (RAM is a global service).                                                                         |
| Resources created | RAM Role (only if it doesn't exist), attachment of the Alibaba Cloud system policy `AliyunKMSFullAccess`. |

| Permission            | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AliyunKMSFullAccess` | Alibaba Cloud system policy that Alibaba Cloud requires on this role for encrypted snapshot sharing. The ECS service of the Cortex Cloud scanning account uses it to decrypt the encrypted snapshots that you share with it, so that Cortex Cloud can scan them. Only the ECS service of the Cortex Cloud scanning account can assume this role. Cortex Cloud users and other principals can't assume it, and the snapshots are shared only for the duration of the scan. |
