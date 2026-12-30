# Alibaba Cloud resource inventory

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud resource inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-resource-inventory
Products: cortex-cloud-runtime, cortex-cloud
Summary: Understand how Cortex Cloud discovers and inventories Alibaba Cloud resources for security visibility.
The onboarding process creates resources in the customer's Alibaba Cloud account using the Terraform authentication template. All resources are created at the account level. The resources for agentless disk scanning are created only when you enable agentless disk scanning in the onboarding wizard.

| Resource type | Resource name | Purpose |
| --- | --- | --- |
| alicloud_ram_role | CortexPlatformRole | RAM role that Cortex Cloud assumes via OIDC federation. Configured with a trust policy that accepts GCP OIDC tokens with the configured audience. |
| alicloud_ram_policy | Custom Policy | RAM policy with read-only permissions across ECS, OSS, RAM, RDS, VPC, SLB, ActionTrail, CEN, NAS, and SLS services. |
| alicloud_ram_role_policy_attachment | Policy Attachment | Attaches the custom read-only policy to the CortexPlatformRole. |
| alicloud_ram_policy | CortexADSPolicy-`` | (Agentless disk scanning) RAM policy, attached to the CortexPlatformRole, that lets Cortex Cloud create, share, and delete the tagged snapshots and image copies that it scans. |
| RAM role | AliyunECSDiskEncryptDefaultRole | (Agentless disk scanning) Lets the ECS service encrypt disks and snapshots with the KMS key. Created only if it doesn't already exist. |
| RAM role | AliyunECSShareEncryptSnapshotDefaultRole | (Agentless disk scanning) Lets the Cortex Cloud scanning account use the encrypted snapshots shared with it. Created only if it doesn't already exist. |
| KMS key | Default customer-managed key for ECS encryption | (Agentless disk scanning) Encrypts the snapshots that Cortex Cloud creates for scanning. Created in each region in scope, unless a default key already exists. |
| Resource share | ADS-``-`` | (Agentless disk scanning) Shares the encrypted snapshots with the Cortex Cloud scanning account. Created in each region in scope. |
| (OIDC Provider) | OIDC Identity Provider | Alibaba Cloud OIDC identity provider that trusts GCP OIDC tokens issued by Cortex Cloud with the audience alibaba-cortex-wif-``. |
