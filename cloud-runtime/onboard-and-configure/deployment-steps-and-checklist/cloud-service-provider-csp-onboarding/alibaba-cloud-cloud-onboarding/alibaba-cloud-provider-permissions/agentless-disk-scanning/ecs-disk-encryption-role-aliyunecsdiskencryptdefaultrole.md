---
description: >-
  Review the Alibaba Cloud permissions that Cortex Cloud requests for the ECS
  disk encryption role (AliyunECSDiskEncryptDefaultRole) in the Agentless disk
  scanning capability.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# ECS disk encryption role (AliyunECSDiskEncryptDefaultRole)

This Alibaba Cloud default service role lets the ECS service use the KMS key to encrypt the disks and snapshots that Cortex Cloud creates for scanning. If the role already exists in your account, Cortex Cloud adds the ECS service to the role's trust policy and keeps your existing configuration.

|                   |                                                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| Created when      | Account onboarding, when you enable agentless disk scanning and the role doesn't already exist.                      |
| Assigned to       | The Alibaba Cloud ECS service (`ecs.aliyuncs.com`) in your account.                                                  |
| Assignment scope  | Alibaba Cloud account.                                                                                               |
| Used by           | The ECS service, to encrypt the snapshots and image copies that Cortex Cloud creates with the KMS key.               |
| Regional scope    | Global (RAM is a global service).                                                                                    |
| Resources created | RAM Role (only if it doesn't exist), attachment of the Alibaba Cloud system policy `AliyunECSDiskEncryptRolePolicy`. |

| Permission                       | Description                                                                                                                                                                                                                                                                                                    |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AliyunECSDiskEncryptRolePolicy` | Alibaba Cloud system policy that lets the ECS service use KMS keys to encrypt disks and snapshots. Cortex Cloud attaches this policy so that the snapshots and image copies it creates for scanning are encrypted at rest. The policy is assumed only by the ECS service in your account, not by Cortex Cloud. |
