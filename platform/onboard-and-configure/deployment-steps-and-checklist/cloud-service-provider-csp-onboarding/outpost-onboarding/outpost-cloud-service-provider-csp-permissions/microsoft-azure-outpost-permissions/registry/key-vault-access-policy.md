# Key Vault access policy
> Review the Microsoft Azure outpost permissions that Cortex requests for the Key Vault access policy role in the Registry module.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/registry/key-vault-access-policy, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/registry/key-vault-access-policy

[shared B0037]

| Permission | Assigned To (Component) | Applies To (Scope) | Principal (Identity) | Description |
|---|---|---|---|---|
| Key Vault secrets: get / list | `cortex-<keyvault>` (Key Vault access policy) | Resource group | registry (`registry-outpost-id`) managed identity | Key Vault access policy granting the registry scanner read access to secrets (e.g. unmanaged registry credentials) needed during registry scans. |
