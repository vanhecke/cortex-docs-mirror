---
tags:
  - cortex-xsiam
---

# XDM\_CONST.KUBERNETES\_RESOURCE\_CATEGORY

The Kubernetes resource's category

| Original      | Mapped                                                   | Description                                                                                            |
| ------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| WORKLOAD      | XDM\_CONST.KUBERNETES\_RESOURCE\_CATEGORY\_WORKLOAD      | Represents Kubernetes workload controllers (e.g. Deployment, ReplicaSet) that managed Pods (workload). |
| NETWORK       | XDM\_CONST.KUBERNETES\_RESOURCE\_CATEGORY\_NETWORK       | Represents all network related Kubernetes resources (e.g. Ingress, LoadBalancer).                      |
| IDENTITY      | XDM\_CONST.KUBERNETES\_RESOURCE\_CATEGORY\_IDENTITY      | Represents all identity related Kubernetes resources (e.g. ServiceAccount, Role, RoleBinding)          |
| CONFIGURATION | XDM\_CONST.KUBERNETES\_RESOURCE\_CATEGORY\_CONFIGURATION | Represents all configuration related Kubernetes resources (e.g. ConfigMap, Secret)                     |
