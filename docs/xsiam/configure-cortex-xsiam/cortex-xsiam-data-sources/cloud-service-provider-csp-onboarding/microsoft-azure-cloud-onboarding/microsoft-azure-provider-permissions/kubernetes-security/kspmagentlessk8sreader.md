# KSPMAgentlessK8sReader

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Microsoft Azure cloud onboarding > Microsoft Azure provider permissions > Kubernetes Security permissions > KSPMAgentlessK8sReader
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security/kspmagentlessk8sreader
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security/kspmagentlessk8sreader
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security/kspmagentlessk8sreader
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security/kspmagentlessk8sreader
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/microsoft-azure-cloud-onboarding/microsoft-azure-provider-permissions/kubernetes-security/kspmagentlessk8sreader
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam
Summary: Review the Microsoft Azure permissions that Cortex XSIAM requests for the KSPMAgentlessK8sReader role in the Kubernetes Security capability.

Cortex XSIAM provisions the `KSPMAgentlessK8sReader` custom role and assigns it to the Cortex XSIAM principal at the subscription scope, granting read-only Kubernetes API access to your Azure Kubernetes Service (AKS) clusters. The role holds one control-plane action that retrieves the cluster credential, plus a set of read-only data actions that read Kubernetes resources across namespaces, workloads, networking, access control, and cluster state. Every data action is a read, and the single control-plane action retrieves a credential without changing any cluster or subscription configuration, so the role grants no more than the read access the capability requires. Cortex XSIAM authenticates with a short-lived Entra ID token at scan time.

|  |  |
| --- | --- |
| Created when | Kubernetes Security capability enabled. |
| Assigned to | Cortex XSIAM service principal. |
| Scope | Subscription. |

**`KSPMAgentlessK8sReader` permissions:**

**Microsoft.ContainerService/managedClusters/apps/daemonsets/read**
- Purpose: Read the DaemonSet workloads in your AKS clusters. Cortex XSIAM uses this to assess the posture of node-level workloads. This read-only access supports posture assessment without modifying any workload.

**Microsoft.ContainerService/managedClusters/apps/deployments/read**
- Purpose: Read the Deployment workloads in your AKS clusters. Cortex XSIAM uses this to assess the posture of your deployed applications. This read-only access supports posture assessment without modifying any workload.

**Microsoft.ContainerService/managedClusters/apps/replicasets/read**
- Purpose: Read the ReplicaSet workloads in your AKS clusters. Cortex XSIAM uses this to assess the posture of the pod replicas that back your Deployments. This read-only access supports posture assessment without modifying any workload.

**Microsoft.ContainerService/managedClusters/apps/statefulsets/read**
- Purpose: Read the StatefulSet workloads in your AKS clusters. Cortex XSIAM uses this to assess the posture of stateful applications. This read-only access supports posture assessment without modifying any workload.

**Microsoft.ContainerService/managedClusters/batch/cronjobs/read**
- Purpose: Read the CronJob objects in your AKS clusters. Cortex XSIAM uses this to assess the posture of scheduled jobs. This read-only access supports posture assessment without modifying any workload.

**Microsoft.ContainerService/managedClusters/batch/jobs/read**
- Purpose: Read the Job objects in your AKS clusters. Cortex XSIAM uses this to assess the posture of batch workloads. This read-only access supports posture assessment without modifying any workload.

**Microsoft.ContainerService/managedClusters/configmaps/read**
- Purpose: Read the ConfigMaps in your AKS clusters. Cortex XSIAM uses this to assess the posture of non-sensitive configuration data supplied to your workloads. This read-only access supports posture assessment without modifying any configuration.

**Microsoft.ContainerService/managedClusters/discovery.k8s.io/endpointslices/read**
- Purpose: Read the EndpointSlice objects in your AKS clusters. Cortex XSIAM uses this to assess the posture of the network endpoints that back your Services. This read-only access supports posture assessment without modifying any network configuration.

**Microsoft.ContainerService/managedClusters/endpoints/read**
- Purpose: Read the Endpoints objects in your AKS clusters. Cortex XSIAM uses this to assess the posture of the network endpoints that back your Services. This read-only access supports posture assessment without modifying any network configuration.

**Microsoft.ContainerService/managedClusters/listClusterUserCredential/action**
- Purpose: Retrieve AKS user kubeconfig. Cortex XSIAM extracts the cluster CA certificate from it, to authenticate the cluster's Kubernetes API and read configuration for posture assessment. This is the one control-plane action the role holds, and Cortex XSIAM creates no cloud-side configuration on your cluster; all subsequent reads use read-only data actions.

**Microsoft.ContainerService/managedClusters/namespaces/read**
- Purpose: Read the namespaces in your AKS clusters. Cortex XSIAM uses this to enumerate the namespaces it assesses and to scope posture assessment to the resources within each namespace. This read-only access supports posture assessment without modifying any configuration.

**Microsoft.ContainerService/managedClusters/networking.k8s.io/ingresses/read**
- Purpose: Read the Ingress objects in your AKS clusters. Cortex XSIAM uses this to assess the posture of external access routes into your Services. This read-only access supports posture assessment without modifying any network configuration.

**Microsoft.ContainerService/managedClusters/networking.k8s.io/networkpolicies/read**
- Purpose: Read the NetworkPolicy objects in your AKS clusters. Cortex XSIAM uses this to assess the posture of pod-to-pod and pod-to-external network controls. This read-only access supports posture assessment without modifying any network configuration.

**Microsoft.ContainerService/managedClusters/nodes/read**
- Purpose: Read the nodes in your AKS clusters. Cortex XSIAM uses this to assess the posture of the compute nodes and to link each node to its underlying Azure virtual machine. This read-only access supports posture assessment without modifying any node.

**Microsoft.ContainerService/managedClusters/pods/read**
- Purpose: Read the pods in your AKS clusters. Cortex XSIAM uses this to assess the posture of running workloads and to read the container image references reported in pod status. This read-only access supports posture assessment without modifying any workload.

**Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/clusterrolebindings/read**
- Purpose: Read the ClusterRoleBindings in your AKS clusters. Cortex XSIAM uses this to assess the posture of cluster-wide role assignments. This read-only access supports posture assessment without modifying any access control configuration.

**Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/clusterroles/read**
- Purpose: Read the ClusterRoles in your AKS clusters. Cortex XSIAM uses this to assess the posture of cluster-wide permission sets. This read-only access supports posture assessment without modifying any access control configuration.

**Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/rolebindings/read**
- Purpose: Read the RoleBindings in your AKS clusters. Cortex XSIAM uses this to assess the posture of namespace-scoped role assignments. This read-only access supports posture assessment without modifying any access control configuration.

**Microsoft.ContainerService/managedClusters/rbac.authorization.k8s.io/roles/read**
- Purpose: Read the Roles in your AKS clusters. Cortex XSIAM uses this to assess the posture of namespace-scoped permission sets. This read-only access supports posture assessment without modifying any access control configuration.

**Microsoft.ContainerService/managedClusters/secrets/read**
- Purpose: Read the Kubernetes secrets in your AKS clusters. Cortex XSIAM uses this to inventory every secret object, including unreferenced secrets, and to assess secret posture based on properties such as name, namespace, type, and key presence. This is a read-only, sensitive permission: Azure does not provide a narrower metadata-only equivalent, so this permission combines the get and list operations and returns complete secret objects, whose values are base64-encoded rather than encrypted in the API response. Cortex XSIAM posture checks evaluate secret metadata and do not require the secret values themselves, and Cortex XSIAM does not modify any secret. This is the least-privilege Azure permission that preserves complete secret inventory and the associated posture coverage.

**Microsoft.ContainerService/managedClusters/serviceaccounts/read**
- Purpose: Read the service accounts in your AKS clusters. Cortex XSIAM uses this to assess the posture of the identities your workloads run as. This read-only access supports posture assessment without modifying any identity configuration.

**Microsoft.ContainerService/managedClusters/services/read**
- Purpose: Read the Service objects in your AKS clusters. Cortex XSIAM uses this to assess the posture of how your workloads are exposed on the network. This read-only access supports posture assessment without modifying any network configuration.
