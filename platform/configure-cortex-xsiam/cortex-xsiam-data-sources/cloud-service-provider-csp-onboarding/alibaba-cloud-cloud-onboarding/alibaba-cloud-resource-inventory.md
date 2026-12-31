# Alibaba Cloud resource inventory
> Inventory Alibaba Cloud resources for Cortex onboarding.
Applies to: XSIAM XDR CLOUD-PM
Topics: data-ingestion, onboarding
Other versions: CLOUD-RT `../../../../onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-resource-inventory.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-resource-inventory, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-resource-inventory, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-resource-inventory

The onboarding process creates resources in the customer's Alibaba Cloud account using the Terraform authentication template. All resources are created at the account level.

| Resource type | Resource name | Purpose |
|---|---|---|
| alicloud_ram_role | CortexPlatformRole | RAM role that Cortex assumes via OIDC federation. Configured with a trust policy that accepts GCP OIDC tokens with the configured audience. |
| alicloud_ram_policy | Custom Policy | RAM policy with read-only permissions across ECS, OSS, RAM, RDS, VPC, SLB, ActionTrail, CEN, NAS, and SLS services. |
| alicloud_ram_role_policy_attachment | Policy Attachment | Attaches the custom read-only policy to the CortexPlatformRole. |
| (OIDC Provider) | OIDC Identity Provider | Alibaba Cloud OIDC identity provider that trusts GCP OIDC tokens issued by Cortex with the audience alibaba-cortex-wif-`&#x3C;tenantID>`. |
