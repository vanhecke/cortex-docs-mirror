# Kubernetes resources inventory

Path: Kubernetes Security > Explore and investigate > Inventory > Kubernetes resources inventory
Source: https://cortex-docs.paloaltonetworks.com/kubernetes-security/explore-and-investigate/inventory/kubernetes-resources-inventory
Products: cortex-cloud, kspm
Summary: View Kubernetes objects discovered in your connected clusters.
The Kubernetes Resources page provides a detailed microview of the individual components deployed inside your connected Kubernetes clusters. The Kubernetes resources are tracked and managed within the broader Unified Asset Inventory (UAI). You can access the Kubernetes Resources page by navigating to Modules → Kubernetes Security → Kubernetes Assets Inventory → Kubernetes Resources or from Inventory → Assets → Kubernetes Resources.

The Kubernetes Resource page is a very granular inventory of Kubernetes objects discovered by the Kubernetes Connector:

* Workloads: Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs, and CronJobs
* Identity: ServiceAccounts, ClusterRoles, Roles, RoleBindings, and ClusterRoleBindings
* Network/Configuration: Services, Endpoints, Ingresses, NetworkPolicies, ConfigMaps, and Secrets

> **Note:** **Note**: For private EKS and AKS clusters covered by agentless disk scanning, the inventory is limited to nodes, Pods, workloads with running Pods, namespaces, and mounted `ConfigMap` resources. Identity and network resources aren't collected. For details, see [Agentless coverage for private clusters](../../onboard-and-configure/agentless-kubernetes-security/agentless-coverage-for-private-clusters.md).

Use the filter at the top of the page to customize precisely which resources you want to view. Selecting any resource in the inventory opens the detailed asset card. The asset card provides a detailed overview, including asset properties, such as its ID, provider, region, and the cluster it belongs to. It also includes a clickable relationship graph to visualize and understand the full context and dependencies of the resource within the cluster. The asset card also includes the resource's code and vulnerability findings.
