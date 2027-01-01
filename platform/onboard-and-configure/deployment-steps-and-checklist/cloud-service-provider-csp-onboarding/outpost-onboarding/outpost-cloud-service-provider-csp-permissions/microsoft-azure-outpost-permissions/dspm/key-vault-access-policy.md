# Key Vault access policy
> Review the Microsoft Azure Key Vault permissions that the Cortex DSPM scanner uses in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/key-vault-access-policy, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/key-vault-access-policy

Access policy that lets the DSPM scanner read the secrets that it needs from the outpost key vault.

Created: For outposts that you deployed with an earlier template. The current template gives the same access through a read-only Azure role instead.
Assigned to: The DSPM scanner managed identity (`dspm-{suffix}`).
Assignment scope: The outpost key vault.
Used by: The DSPM scanner VMs, to read the secrets that a scan needs.

**Key Vault access policy permissions:**

| Permission | Purpose |
|---|---|
| Key Vault secrets: get / list | Key Vault access policy granting the DSPM scanner read access to secrets needed during data classification scans. |
