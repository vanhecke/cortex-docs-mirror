# Key Vault access policy
> Review the Microsoft Azure Key Vault permissions that Cortex uses to manage secrets in an outpost.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/key-vault-access-policy, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/required-base-permissions/key-vault-access-policy

Access policy that lets Cortex create, read, and delete the secrets that the outpost uses in its key vault.

Created: For outposts that you deployed with an earlier template. The current template gives the same access through the main outpost role instead.
Assigned to: The service principal of the outpost app registration.
Assignment scope: The outpost key vault.
Used by: Cortex, to manage the secrets that a scan needs.

**Key Vault access policy permissions:**

| Permission | Purpose |
|---|---|
| Key Vault secrets: get / delete / list / purge / set | Key Vault access policy granting the orchestrator full secret lifecycle management for secrets used by the outpost (e.g. unmanaged registry credentials). |
