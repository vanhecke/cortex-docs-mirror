# Phase 3: Create security capability roles

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Management group or tenant scope > Phase 3: Create security capability roles
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-management-group-or-tenant-scope/phase-3-create-security-capability-roles
Products: cortex-cloud
Part: 2 of 3
### 3.1 DSPM - Data Security Posture Management (optional)

**Module:** DSPM

Execute the steps in this section if you enabled Data Security Posture Management in the Azure onboarding wizard in Cortex.

#### 3.1.1 Create the Cortex-DSPM custom role

Execute the following command to create the Cortex-DSPM custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-DSPM.json << EOF
{
  "Name": "<DSPM_ROLE_NAME>",
  "IsCustom": true,
  "Description": "DSPM control-plane actions: PE approvals, SQL writes, storage/cosmos/cognitive reads. Data-plane perms are in Cortex-DSPM-Data, assigned per subscription.",
  "Actions": [
    "Microsoft.Storage/storageAccounts/PrivateEndpointConnectionsApproval/action",
    "Microsoft.Sql/servers/databases/write",
    "Microsoft.Sql/managedInstances/databases/write",
    "Microsoft.Storage/storageAccounts/read",
    "Microsoft.Storage/storageAccounts/blobServices/containers/read",
    "Microsoft.Storage/storageAccounts/fileServices/shares/read",
    "Microsoft.Search/searchServices/read",
    "Microsoft.Search/searchServices/indexes/read",
    "Microsoft.Search/searchServices/indexers/read",
    "Microsoft.Search/searchServices/dataSources/read",
    "Microsoft.Search/searchServices/listAdminKeys/action",
    "Microsoft.Search/searchServices/listQueryKeys/action",
    "Microsoft.Search/searchServices/PrivateEndpointConnectionsApproval/action",
    "Microsoft.DocumentDB/databaseAccounts/readOnlyKeys/action"
  ],
  "DataActions": [],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-DSPM.json
```

Where:

* `<DSPM_ROLE_NAME>` is your chosen role name (e.g., `Cortex-DSPM`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.1.2 Assign the Cortex-DSPM custom role at root management group

```bash
az role assignment create   --role "<DSPM_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/providers/Microsoft.Management/managementGroups/<MG_ID>"
```

Where:

* `<DSPM_ROLE_NAME>` is your chosen role name (e.g., `Cortex-DSPM`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.1.3 Create the Cortex-DSPM-Data custom role

Execute the following command to create the Cortex-DSPM-Data custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-DSPM-Data.json << EOF
{
  "Name": "<DSPM_DATA_ROLE_NAME>",
  "IsCustom": true,
  "Description": "DSPM data-plane (storage blob/file read, Cognitive Services read). Defined at MG scope, assigned per child subscription. Paired with Cortex-DSPM control-plane role.",
  "Actions": [],
  "DataActions": [
    "Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read",
    "Microsoft.Storage/storageAccounts/fileServices/fileshares/files/read",
    "Microsoft.CognitiveServices/accounts/OpenAI/files/read",
    "Microsoft.CognitiveServices/accounts/OpenAI/fine-tunes/read",
    "Microsoft.CognitiveServices/accounts/OpenAI/models/read",
    "Microsoft.CognitiveServices/accounts/AIServices/connections/read",
    "Microsoft.CognitiveServices/accounts/AIServices/fine_tuning/read",
    "Microsoft.CognitiveServices/accounts/AIServices/agents/read",
    "Microsoft.Search/searchServices/indexes/documents/read",
    "Microsoft.CognitiveServices/accounts/AIServices/assets/read"
  ],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-DSPM-Data.json
```

Where:

* `<DSPM_DATA_ROLE_NAME>` is your chosen role name (e.g., `Cortex-DSPM-Data`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.1.4 Provision the Cortex resource group and the Cortex-DSPM-RG custom role

Use these commands to provision the dedicated `<RG_NAME>` resource group within your child subscription and define the custom role at the root management group scope.

```bash
# Per child subscription: create the shared resource group
az account set --subscription "<CHILD_SUBSCRIPTION_ID>"
az group create   --name "<RG_NAME>"   --location "<LOCATION>"   --tags managed_by=paloaltonetworks

# Once at MG scope: define the RG-scoped role
cat > /tmp/Cortex-DSPM-RG.json << EOF
{
  "Name": "<DSPM_RG_ROLE_NAME>",
  "IsCustom": true,
  "Description": "DSPM resource-group-scoped: VNET/subnet/NSG/RouteTable/SQL writes inside the shared resource group. Defined at MG scope, assigned per child RG.",
  "Actions": [
    "*/read",
    "Microsoft.Network/routeTables/write",
    "Microsoft.Network/routeTables/join/action",
    "Microsoft.Network/routeTables/delete",
    "Microsoft.Network/virtualNetworks/delete",
    "Microsoft.Network/virtualNetworks/join/action",
    "Microsoft.Network/virtualNetworks/subnets/delete",
    "Microsoft.Network/virtualNetworks/subnets/join/action",
    "Microsoft.Network/virtualNetworks/subnets/write",
    "Microsoft.Network/virtualNetworks/write",
    "Microsoft.Network/networkSecurityGroups/securityRules/write",
    "Microsoft.Network/networkSecurityGroups/securityRules/delete",
    "Microsoft.Network/networkSecurityGroups/join/action",
    "Microsoft.Network/networkSecurityGroups/delete",
    "Microsoft.Network/networkSecurityGroups/write",
    "Microsoft.Sql/servers/databases/read",
    "Microsoft.Sql/servers/databases/write",
    "Microsoft.Sql/servers/databases/resume/action",
    "Microsoft.Sql/servers/databases/delete",
    "Microsoft.Sql/servers/delete",
    "Microsoft.Sql/servers/write",
    "Microsoft.Sql/servers/virtualNetworkRules/write",
    "Microsoft.Sql/servers/privateEndpointConnectionsApproval/action",
    "Microsoft.Sql/managedInstances/*"
  ],
  "DataActions": [],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-DSPM-RG.json
```

Where:

* `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription
* `<RG_NAME>` is your chosen resource group name (e.g. `cortex-dspm-rg`)
* `<LOCATION>` is the Azure region where you want to create your resource group (e.g. `eastus`)
* `<DSPM_RG_ROLE_NAME>` is your chosen role name (e.g. `Cortex-DSPM-RG`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.1.5 Assign the three subscription-level DSPM roles to each child subscription

Execute this script block for every child subscription to target the correct subscription and assign the custom data, resource group, and Key Vault roles to the Cortex service principal:

```bash
az account set --subscription "<CHILD_SUBSCRIPTION_ID>"
az role assignment create --role "<DSPM_DATA_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/subscriptions/<CHILD_SUBSCRIPTION_ID>"

az role assignment create --role "<DSPM_RG_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/subscriptions/<CHILD_SUBSCRIPTION_ID>/resourceGroups/<RG_NAME>"

az role assignment create --role "Key Vault Crypto Service Encryption User"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/subscriptions/<CHILD_SUBSCRIPTION_ID>"
```

Where:

* `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription
* `<DSPM_DATA_ROLE_NAME>` is your chosen role name (e.g., `Cortex-DSPM-Data`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<DSPM_RG_ROLE_NAME>` is your chosen role name (e.g. `Cortex-DSPM-RG`)

***

### 3.2 ADS - Agentless Disk Scanning (optional)

**Module:** ADS

Execute the steps in this section if you enabled Agentless Disk Scanning in the Azure onboarding wizard in Cortex.

#### 3.2.1 Create the Cortex-ADS custom role

Execute the following commands to create the Cortex-ADS custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-ADS.json << EOF
{
  "Name": "<ADS_ROLE_NAME>",
  "IsCustom": true,
  "Description": "ADS subscription-scoped: snapshots, gallery image versions, disks, VM tagging.",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/snapshots/read",
    "Microsoft.Compute/snapshots/write",
    "Microsoft.Compute/disks/write",
    "Microsoft.Compute/disks/read",
    "Microsoft.Compute/disks/delete",
    "Microsoft.Compute/galleries/images/read",
    "Microsoft.Compute/images/read",
    "Microsoft.Compute/galleries/images/versions/read",
    "Microsoft.Compute/disks/beginGetAccess/action"
  ],
  "DataActions": [],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-ADS.json
```

Where:

* `<ADS_ROLE_NAME>` is your chosen role name (e.g., `Cortex-ADS`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.2.2 Assign the Cortex-ADS custom role at root management group

```bash
az role assignment create   --role "<ADS_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/providers/Microsoft.Management/managementGroups/<MG_ID>"
```

Where:

* `<ADS_ROLE_NAME>` is your chosen role name (e.g., `Cortex-ADS`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.2.3 Create the shared image gallery

Repeat this step for each child subscription. Note that the specific host subscription's gallery resource ID is the value you will report back to Cortex during Phase 5.

```bash
az account set --subscription "<CHILD_SUBSCRIPTION_ID>"
az group create --name "<RG_NAME>" --location "<LOCATION>"   --tags managed_by=paloaltonetworks

az sig create   --resource-group "<RG_NAME>"   --gallery-name "<ADS_GALLERY_NAME>"   --location "<LOCATION>"   --tags managed_by=paloaltonetworks

# On the host subscription, store the gallery ID to report back to Cortex
export ADS_IMAGE_GALLERY_RESOURCE_ID=$(az sig show   --resource-group "<RG_NAME>"   --gallery-name "<ADS_GALLERY_NAME>"   --query id -o tsv)
echo "ADS_IMAGE_GALLERY_RESOURCE_ID=${ADS_IMAGE_GALLERY_RESOURCE_ID}"
```

Where:

* `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription
* `<RG_NAME>` is your chosen resource group name (e.g. `cortex-ads-rg`)
* `<LOCATION>` is the Azure region where you want to create your resource group (e.g. `eastus`)
* `<ADS_GALLERY_NAME>` is your chosen gallery name (e.g. `cortex_ads_gallery`)

#### 3.2.4 Create the Cortex-ADS-RG custom role

Execute the following command to create the Cortex-ADS-RG custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-ADS-RG.json << EOF
{
  "Name": "<ADS_RG_ROLE_NAME>",
  "IsCustom": true,
  "Description": "ADS resource-group-scoped: snapshot operations and gallery write inside the shared resource group. Defined at MG scope, assigned per child RG.",
  "Actions": [
    "Microsoft.Compute/snapshots/write",
    "Microsoft.Compute/snapshots/delete",
    "Microsoft.Compute/galleries/images/write",
    "Microsoft.Compute/galleries/images/delete",
    "Microsoft.Compute/galleries/images/versions/read",
    "Microsoft.Compute/galleries/images/versions/write",
    "Microsoft.Compute/galleries/images/versions/delete"
  ],
  "DataActions": [],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-ADS-RG.json
```

Where:

* `<ADS_RG_ROLE_NAME>` is your chosen role name (e.g., `Cortex-ADS-RG`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.2.5 Assign Cortex-ADS-RG custom role at the resource group scope

Execute the following commands for all child subscriptions to update your active subscription context and create the required resource group assignment:

```bash
az account set --subscription "<CHILD_SUBSCRIPTION_ID>"
az role assignment create --role "<ADS_RG_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/subscriptions/<CHILD_SUBSCRIPTION_ID>/resourceGroups/<RG_NAME>"
```

Where:

* `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription
* `<ADS_RG_ROLE_NAME>` is your chosen role name (e.g., `Cortex-ADS-RG`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<RG_NAME>` is your chosen resource group name (e.g. `cortex-ads-rg`)

***

### 3.3 Registry Scanning (optional)

**Module:** REGISTRY

Execute the steps in this section if you enabled Registry Scanning in the Azure onboarding wizard in Cortex.

#### 3.3.1 Create the Cortex-Registry custom role

Execute the following commands to create the Cortex-Registry custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-Registry.json << EOF
{
  "Name": "<REGISTRY_ROLE_NAME>",
  "IsCustom": true,
  "Description": "Registry scanning (public + private endpoints).",
  "Actions": [
    "Microsoft.ContainerRegistry/registries/pull/read",
    "Microsoft.ContainerRegistry/registries/read",
    "Microsoft.ContainerRegistry/registries/PrivateEndpointConnectionsApproval/action"
  ],
  "DataActions": [],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-Registry.json
```

Where:

* `<REGISTRY_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Registry`)

#### 3.3.2 Assign the Cortex-Registry custom role at the root management group scope

Execute this command once at the management group scope to assign the registry role globally across all inherited child subscriptions:

```bash
az role assignment create   --role "<REGISTRY_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/providers/Microsoft.Management/managementGroups/<MG_ID>"
```

Where:

* `<REGISTRY_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Registry`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

***

