# Phase 2: Platform Identity and Base Role

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Management group or tenant scope > Phase 2: Platform Identity and Base Role
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-management-group-or-tenant-scope/phase-2-platform-identity-and-base-role
Products: cortex-cloud
This phase creates the always-required base role at the root management group scope. Because Azure RBAC inherits downwards, you only define and assign this role once to cover all child subscriptions.

> **Note:** All Azure resources that support tags must include the following tags: `managed_by=paloaltonetworks` (default, always required) Any additional tags you configured in the Azure onboarding wizard in Cortex To add a tag to an Azure resource, use the tag flag in az commands: `--tags managed_by=paloaltonetworks <your_key>=<your_value>`


## Parts

- [Part 2](phase-2-platform-identity-and-base-role--02-2-1-grant-microsoft-graph-api-application-permission-to-the-.md)
- [Part 3](phase-2-platform-identity-and-base-role--03-part-3.md)
- [Part 4](phase-2-platform-identity-and-base-role--04-2-3-assign-cortex-platform-base-at-the-root-management-group.md)
