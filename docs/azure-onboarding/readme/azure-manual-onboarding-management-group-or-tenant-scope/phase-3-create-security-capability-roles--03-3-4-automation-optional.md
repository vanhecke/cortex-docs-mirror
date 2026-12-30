# Phase 3: Create security capability roles

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Management group or tenant scope > Phase 3: Create security capability roles
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-management-group-or-tenant-scope/phase-3-create-security-capability-roles
Products: cortex-cloud
Part: 3 of 3
### 3.4 Automation (optional)

**Module:** AUTOMATION

Execute the steps in this section if you enabled Automation in the Azure onboarding wizard in Cortex.

#### 3.4.1 Create the Cortex-Automation custom role for the control plane only

Azure prevents roles with data-plane permissions from being assigned at the management group scope, so the data-plane permissions must be separated into a distinct subscription-level role (detailed in section 3.4.3). Note that while the data-plane permissions are made per subscription, you define the Cortex-Automation custom role for the control plane only once at the root management group level.

```bash
cat > /tmp/Cortex-Automation.json << EOF
{
  "Name": "<AUTOMATION_ROLE_NAME>",
  "IsCustom": true,
  "Description": "Automation control-plane actions (MG-assignable). Data-plane perms are in Cortex-Automation-Data, assigned per subscription.",
  "Actions": [
    "Microsoft.Network/networkSecurityGroups/read",
    "Microsoft.Network/networkSecurityGroups/securityRules/read",
    "Microsoft.Network/networkSecurityGroups/securityRules/write",
    "Microsoft.Network/networkSecurityGroups/securityRules/delete",
    "Microsoft.Network/networkInterfaces/read",
    "Microsoft.Network/publicIPAddresses/read",
    "Microsoft.Storage/storageAccounts/read",
    "Microsoft.Storage/storageAccounts/write",
    "Microsoft.Storage/storageAccounts/blobServices/read",
    "Microsoft.Storage/storageAccounts/blobServices/write",
    "Microsoft.Storage/storageAccounts/blobServices/containers/delete",
    "Microsoft.Storage/storageAccounts/blobServices/containers/write",
    "Microsoft.Storage/storageAccounts/blobServices/containers/read",
    "Microsoft.Storage/storageAccounts/blobServices/containers/setAcl/action",
    "Microsoft.Authorization/policyAssignments/read",
    "Microsoft.Authorization/policyAssignments/write",
    "Microsoft.Web/sites/config/read",
    "Microsoft.Web/sites/config/write",
    "Microsoft.Web/sites/read",
    "Microsoft.Web/sites/write",
    "Microsoft.DBforMySQL/flexibleServers/configurations/read",
    "Microsoft.DBforMySQL/flexibleServers/configurations/write",
    "Microsoft.Insights/logprofiles/read",
    "Microsoft.Insights/logprofiles/write",
    "Microsoft.Compute/disks/read",
    "Microsoft.Compute/disks/write",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/powerOff/action",
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.ContainerRegistry/registries/read",
    "Microsoft.ContainerRegistry/registries/write",
    "Microsoft.KeyVault/vaults/read",
    "Microsoft.KeyVault/vaults/write",
    "Microsoft.Sql/servers/databases/securityAlertPolicies/read",
    "Microsoft.Sql/servers/databases/securityAlertPolicies/write",
    "Microsoft.DocumentDB/databaseAccounts/read",
    "Microsoft.DocumentDB/databaseAccounts/write",
    "Microsoft.Sql/servers/databases/transparentDataEncryption/read",
    "Microsoft.Sql/servers/databases/transparentDataEncryption/write",
    "Microsoft.Resources/subscriptions/read",
    "Microsoft.Resources/subscriptions/resourceGroups/read",
    "Microsoft.Consumption/usageDetails/read",
    "Microsoft.Consumption/budgets/read",
    "Microsoft.CostManagement/forecast/read",
    "Microsoft.Network/networkSecurityGroups/write",
    "Microsoft.Network/networkInterfaces/write",
    "Microsoft.Network/virtualNetworks/subnets/join/action",
    "Microsoft.Network/publicIPAddresses/join/action",
    "Microsoft.Network/networkSecurityGroups/join/action",
    "Microsoft.Network/loadBalancers/backendAddressPools/join/action"
  ],
  "DataActions": [],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-Automation.json
```

Where:

* `<AUTOMATION_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Automation`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.4.2 Assign the Cortex-Automation custom role at the root management group scope

```bash
az role assignment create   --role "<AUTOMATION_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/providers/Microsoft.Management/managementGroups/<MG_ID>"
```

Where:

* `<AUTOMATION_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Automation`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.4.3 Create the Cortex-Automation-Data custom role

Execute the following commands to create the Cortex-Automation-Data custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-Automation-Data.json << EOF
{
  "Name": "<AUTOMATION_DATA_ROLE_NAME>",
  "IsCustom": true,
  "Description": "Automation data-plane (blob read/write/tags). Defined at MG scope, assigned per child subscription. Paired with Cortex-Automation control-plane role.",
  "Actions": [],
  "DataActions": [
    "Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read",
    "Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags/read",
    "Microsoft.Storage/storageAccounts/blobServices/containers/blobs/tags/write",
    "Microsoft.Storage/storageAccounts/blobServices/containers/blobs/write"
  ],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-Automation-Data.json
```

Where:

* `<AUTOMATION_DATA_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Automation-Data`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.4.4 Assign the Cortex-Automation-Data custom role to each child subscription

```bash
az account set --subscription "<CHILD_SUBSCRIPTION_ID>"
az role assignment create --role "<AUTOMATION_DATA_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/subscriptions/<CHILD_SUBSCRIPTION_ID>"
```

Where:

* `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription
* `<AUTOMATION_DATA_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Automation-Data`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant

***

### 3.5 Serverless Scanning (optional)

**Module:** SERVERLESS

Execute the steps in this section if you enabled **Serverless Functions Scanning** in the Azure onboarding wizard in Cortex.

The permissions required for scanning public serverless functions are already covered by the Cortex-Platform-Base role created in Phase 2. If **Allow connection to private serverless functions** is enabled in the wizard (it's enabled by default), complete the following steps so that Cortex can approve private endpoint connections to the storage accounts used by your Azure Functions.

#### **3.5.1 Create the Cortex-Serverless-Private custom role**

Execute the following commands to create the Cortex-Serverless-Private custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-Serverless-Private.json << EOF
{
  "Name": "<SERVERLESS_PRIVATE_ROLE_NAME>",
  "IsCustom": true,
  "Description": "Serverless scanning (private endpoints): approves private endpoint connections to storage accounts used by Azure Functions.",
  "Actions": [
    "Microsoft.Storage/storageAccounts/PrivateEndpointConnectionsApproval/action"
  ],
  "DataActions": [],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-Serverless-Private.json
```

Where:

* `<SERVERLESS_PRIVATE_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Serverless-Private`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### **3.5.2 Assign the Cortex-Serverless-Private custom role at the root management group scope**

Execute this command once at the management group scope to assign the role across all inherited child subscriptions:

```bash
az role assignment create   --role "<SERVERLESS_PRIVATE_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/providers/Microsoft.Management/managementGroups/<MG_ID>"
```

Where:

* `<SERVERLESS_PRIVATE_ROLE_NAME>` is your chosen role name (e.g., `Cortex-Serverless-Private`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

***

### 3.6 Kubernetes Security (optional)

**Module:** KUBERNETES

Execute the steps in this section if you enabled Kubernetes Security in the Azure onboarding wizard in Cortex. Enable this section if you have Kubernetes Security enabled in the Cortex Console. Because this custom role contains data-plane actions (`DataActions`), the role definition must be created and assigned individually within each child subscription.

#### 3.6.1 Create the Cortex-KSPM custom role

Execute the following commands to create the Cortex-KSPM custom role. This step is performed only once at the root management group level.

```bash
cat > /tmp/Cortex-KSPM.json << EOF
{
  "Name": "<KSPM_ROLE_NAME>",
  "IsCustom": true,
  "Description": "KSPM Agentless K8s Reader: lists AKS cluster-user credentials and reads Kubernetes data-plane resources via Azure RBAC for Kubernetes Authorization. Defined at MG scope, assigned per child subscription.",
  "Actions": [
    "Microsoft.ContainerService/managedClusters/listClusterUserCredential/action"
  ],
  "DataActions": [
    "Microsoft.ContainerService/managedClusters/namespaces/read",
    "Microsoft.ContainerService/managedClusters/pods/read",
    "Microsoft.ContainerService/managedClusters/services/read",
    "Microsoft.ContainerService/managedClusters/endpoints/read",
    "Microsoft.ContainerService/managedClusters/configmaps/read",
    "Microsoft.ContainerService/managedClusters/serviceaccounts/read",
    "Microsoft.ContainerService/managedClusters/nodes/read",
    "Microsoft.ContainerService/managedClusters/secrets/read",
    "Microsoft.ContainerService/managedClusters/apps/deployments/read",
    "Microsoft.ContainerService/managedClusters/apps/replicasets/read",
    "Microsoft.ContainerService/managedClusters/apps/statefulsets/read",
    "Microsoft.ContainerService/managedClusters/apps/daemonsets/read",
    "Microsoft.ContainerService/managedClusters/batch/jobs/read",
    "Microsoft.ContainerService/managedClusters/batch/cronjobs/read",
    "Microsoft.ContainerService/managedClusters/networking.k8s.io/ingresses/read",
    "Microsoft.ContainerService/managedClusters/networking.k8s.io/networkpolicies/read",
    "Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/roles/read",
    "Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/clusterroles/read",
    "Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/rolebindings/read",
    "Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/clusterrolebindings/read",
    "Microsoft.ContainerService/managedClusters/discovery.k8s.io/endpointslices/read"
  ],
  "NotActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/providers/Microsoft.Management/managementGroups/<MG_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-KSPM.json
```

Where:

* `<KSPM_ROLE_NAME>` is your chosen role name (e.g., `Cortex-KSPM`)
* `<MG_ID>` is the root management group name (or tenant ID for tenant root management group scope)

#### 3.6.2 Assign the Cortex-KSPM custom role to each child subscription

```bash
az role assignment create --role "<KSPM_ROLE_NAME>"   --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal   --scope "/subscriptions/<CHILD_SUBSCRIPTION_ID>"
```

Where:

* `<KSPM_ROLE_NAME>` is your chosen role name (e.g., `Cortex-KSPM`)
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant
* `<CHILD_SUBSCRIPTION_ID>` is the ID of the child subscription
