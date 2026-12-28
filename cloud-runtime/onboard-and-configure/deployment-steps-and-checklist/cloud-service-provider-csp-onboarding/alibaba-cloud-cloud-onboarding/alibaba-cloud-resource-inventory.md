---
description: >-
  Understand how Cortex Cloud discovers and inventories Alibaba Cloud resources
  for security visibility.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Alibaba Cloud resource inventory

The onboarding process creates resources in the customer's Alibaba Cloud account using the Terraform authentication template. All resources are created at the account level. The resources for agentless disk scanning are created only when you enable agentless disk scanning in the onboarding wizard.

<table><thead><tr><th width="213.90234375">Resource type</th><th width="179.12109375">Resource name</th><th>Purpose</th></tr></thead><tbody><tr><td>alicloud_ram_role</td><td>CortexPlatformRole</td><td>RAM role that Cortex Cloud assumes via OIDC federation. Configured with a trust policy that accepts GCP OIDC tokens with the configured audience.</td></tr><tr><td>alicloud_ram_policy</td><td>Custom Policy</td><td>RAM policy with read-only permissions across ECS, OSS, RAM, RDS, VPC, SLB, ActionTrail, CEN, NAS, and SLS services.</td></tr><tr><td>alicloud_ram_role_policy_attachment</td><td>Policy Attachment</td><td>Attaches the custom read-only policy to the CortexPlatformRole.</td></tr><tr><td>alicloud_ram_policy</td><td>CortexADSPolicy-<code>&#x3C;suffix></code></td><td>(Agentless disk scanning) RAM policy, attached to the CortexPlatformRole, that lets Cortex Cloud create, share, and delete the tagged snapshots and image copies that it scans.</td></tr><tr><td>RAM role</td><td>AliyunECSDiskEncryptDefaultRole</td><td>(Agentless disk scanning) Lets the ECS service encrypt disks and snapshots with the KMS key. Created only if it doesn't already exist.</td></tr><tr><td>RAM role</td><td>AliyunECSShareEncryptSnapshotDefaultRole</td><td>(Agentless disk scanning) Lets the Cortex Cloud scanning account use the encrypted snapshots shared with it. Created only if it doesn't already exist.</td></tr><tr><td>KMS key</td><td>Default customer-managed key for ECS encryption</td><td>(Agentless disk scanning) Encrypts the snapshots that Cortex Cloud creates for scanning. Created in each region in scope, unless a default key already exists.</td></tr><tr><td>Resource share</td><td>ADS-<code>&#x3C;suffix></code>-<code>&#x3C;region></code></td><td>(Agentless disk scanning) Shares the encrypted snapshots with the Cortex Cloud scanning account. Created in each region in scope.</td></tr><tr><td>(OIDC Provider)</td><td>OIDC Identity Provider</td><td>Alibaba Cloud OIDC identity provider that trusts GCP OIDC tokens issued by Cortex Cloud with the audience alibaba-cortex-wif-<code>&#x3C;tenantID></code>.</td></tr></tbody></table>
