# Phase 3: Create security capability roles

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Subscription Scope > Phase 3: Create security capability roles
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles
Products: cortex-cloud
Part: 3 of 3
### 3.6 Kubernetes Security (optional)

Module: KUBERNETES

Execute the steps in this section if you enabled Kubernetes Security in the Azure onboarding wizard in Cortex.

#### 3.6.1 Create the Cortex-KSPM custom role

```shell
cat > /tmp/Cortex-KSPM.json << EOF
{
  "Name": "<KSPM_ROLE_NAME>",
  "IsCustom": true,
  "Description": "KSPM Agentless K8s Reader: lists AKS cluster-user credentials and reads Kubernetes data-plane resources via Azure RBAC for Kubernetes Authorization.",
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
    "/subscriptions/<SUBSCRIPTION_ID>"
  ]
}
EOF
az role definition create --role-definition /tmp/Cortex-KSPM.json
```

Where:

* `<KSPM_ROLE_NAME>` is your chosen role name (e.g., Cortex-KSPM).
* `<SUBSCRIPTION_ID>` is your subscription ID

#### 3.6.2 Assign the Cortex-KSPM custom role to the Cortex service principal

```shell
az role assignment create \
    --role "<KSPM_ROLE_NAME>" \
    --assignee-object-id "<CORTEX_OBJECT_ID>" --assignee-principal-type ServicePrincipal \
    --scope "/subscriptions/<SUBSCRIPTION_ID>"
```

Where:

* `<KSPM_ROLE_NAME>` is your chosen role name (e.g., Cortex-KSPM).
* `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID, obtained from the identifiers file
* `<SUBSCRIPTION_ID>` is your subscription ID
