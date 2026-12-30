# Phase 3: Create security capability roles

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Management group or tenant scope > Phase 3: Create security capability roles
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-management-group-or-tenant-scope/phase-3-create-security-capability-roles
Products: cortex-cloud
Create the roles in the following sections based on the security capabilities you enabled in the Azure onboarding wizard in Cortex during Phase 1. Since each capability is independent, you only need to apply the permissions for the specific features you selected.

> **Note:** The Azure CLI executes commands against your active default subscription. Always switch your terminal context before deploying each per-child-subscription assignment by running:

> ```bash
> az account set --subscription "<CHILD_SUBSCRIPTION_ID>"
> ```

> Where `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription.


## Parts

- [Part 2](phase-3-create-security-capability-roles--02-3-1-dspm-data-security-posture-management-optional.md)
- [Part 3](phase-3-create-security-capability-roles--03-3-4-automation-optional.md)
