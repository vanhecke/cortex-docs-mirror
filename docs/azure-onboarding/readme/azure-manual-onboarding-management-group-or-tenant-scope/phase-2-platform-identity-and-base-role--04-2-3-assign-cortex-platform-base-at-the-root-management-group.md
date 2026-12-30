# Phase 2: Platform Identity and Base Role

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Management group or tenant scope > Phase 2: Platform Identity and Base Role
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-management-group-or-tenant-scope/phase-2-platform-identity-and-base-role
Products: cortex-cloud
Part: 4 of 4

Where:

* `<PLATFORM_BASE_ROLE_NAME>` is your chosen role name (e.g. `Cortex-Platform-Base`)
* `<MG_ID>` is root management group name (or tenant ID for tenant root management group scope)

> **Note:** **Note:** If you did not enable Serverless Functions Scanning in the Azure onboarding wizard, you can remove `Microsoft.Web/sites/publishxml/action` from the `Actions` list before you create the role. This permission is used only for serverless scanning.

### 2.3 Assign Cortex-Platform-Base at the root management group scope (required)

Azure RBAC automatically propagates this assignment to all current and future child subscriptions.

```bash
az role assignment create   --role "<PLATFORM_BASE_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>"   --assignee-principal-type ServicePrincipal   --scope "/providers/Microsoft.Management/managementGroups/<MG_ID>"
```

Where:

* `<PLATFORM_BASE_ROLE_NAME>` is your chosen role name (e.g. `Cortex-Platform-Base`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<MG_ID>` is root management group name (or tenant ID for tenant root management group scope)

### 2.4 Create the Cortex-Asset Discovery-Data custom role

**Module:** Assets Discovery (data plane)

This subscription-level custom role grants the Cortex service principal data-plane read access to Key Vault keys, certificates, and key rotation policies. Run this for each child subscription.

```bash
cat > /tmp/Cortex-AssetDiscovery-Data.json << EOF
{
  "Name": "<ASSET_DISCOVERY_DATA_ROLE_NAME>",
  "IsCustom": true,
  "Description": "Asset Discovery data-plane reads (Key Vault keys, certificates, key rotation policies). Defined at MG scope, assigned per child subscription.",
  "Actions": [],
  "DataActions": [
    "Microsoft.KeyVault/vaults/keys/read",
    "Microsoft.KeyVault/vaults/certificates/read",
    "Microsoft.KeyVault/vaults/keyrotationpolicies/read"
  ],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-AssetDiscovery-Data.json
```

Where:

* `<ASSET_DISCOVERY_DATA_ROLE_NAME>` is your chosen role name (e.g. `Cortex-Asset Discovery-Data`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

### 2.5 Assign Cortex-AssetDiscovery-Data (per child subscription)

**Module:** Assets Discovery (data plane)

Execute this role assignment across all targeted child subscriptions. Doing so grants the Cortex service principal data-plane read permissions for Key Vault keys, certificates, and key rotation policies within each scope.

```bash
az account set --subscription "<CHILD_SUBSCRIPTION_ID>"
az role assignment create --role "<ASSET_DISCOVERY_DATA_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/subscriptions/<CHILD_SUBSCRIPTION_ID>"
```

Where:

* `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription
* `<ASSET_DISCOVERY_DATA_ROLE_NAME>` is your chosen role name (e.g. `Cortex-Asset Discovery-Data`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant

***
