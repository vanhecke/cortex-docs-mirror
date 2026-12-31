# Key Vault access policy
> Review the Microsoft Azure outpost permissions that Cortex Data Security requests for the Key Vault access policy role in the DSPM module.
Applies to: DSPM
src: data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/outpost-cloud-service-provider-csp-permissions/microsoft-azure-outpost-permissions/dspm/key-vault-access-policy

[shared B0037]

| Permission | Assigned To (Component) | Applies To (Scope) | Principal (Identity) | Description |
|---|---|---|---|---|
| Key Vault secrets: get / list | `cortex-<keyvault>` (Key Vault access policy) | Resource group | dspm (`dspm-outpost-id`) managed identity | Key Vault access policy granting the DSPM scanner read access to secrets needed during data classification scans. |
