---
description: >-
  Scan worker-node disks to secure private EKS and AKS clusters without API
  access.
tags:
  - cortex-cloud
  - kspm
---

# Agentless coverage for private clusters

### Overview

Agentless coverage for private clusters rebuilds your Kubernetes inventory by scanning worker-node disks instead of connecting to a private API server. Cortex Cloud links each rebuilt node to its virtual machine (VM) and running workloads to container images, allowing you to trace vulnerabilities without installing in-cluster components or opening API network access.

### Supported clusters

Agentless coverage for private clusters is an integration with Agentless Disk Scanning (ADS). Coverage applies when the cloud account has the Kubernetes Security capability enabled and the cluster's worker-node VMs are included in an ADS scan. Supported environments include:

* Amazon EKS: When public access to the cluster endpoint is turned off.
* Microsoft Azure AKS: When public network access is set to Disabled, SecuredByPerimeter, or configured as a private cluster.

{% hint style="info" %}
**Note**: Private Google Cloud GKE clusters are not supported agentlessly and require the in-cluster Kubernetes Connector.
{% endhint %}

### Data collection and exclusions

Cortex Cloud rebuilds Kubernetes resources from metadata stored on the worker-node disks.

* **Collected inventory**: Nodes, Pods, Pod Groups, Namespaces (with active pods), mounted Config Maps, and resources owning running pods (ReplicaSets, StatefulSets, DaemonSets, Jobs).
* **Excluded (control plane only)**: Deployments, Services, Ingress, NetworkPolicies, Secrets, ServiceAccounts, RBAC roles/bindings, and admission webhooks.
* **Data privacy**: Sensitive material found on disks (mounted Secret volumes, service account tokens, client certificates) is stripped during collection and is never sent to Cortex Cloud.

### Compliance and evaluation

Because private cluster coverage relies on disk scans, it evaluates running workloads for misconfigurations but does not block deployments or detect real-time activity. Worker nodes are also evaluated against kubelet CIS Benchmarks for EKS and AKS.

| Workload Rule Evaluated                                        | Kubernetes Setting Checked           |
| -------------------------------------------------------------- | ------------------------------------ |
| Minimize admission of privileged containers                    | `Container privileged`               |
| Minimize admission of root containers                          | `Container runAsUser`                |
| Minimize sharing host network namespace                        | `Pod hostNetwork`                    |
| Minimize sharing host process-ID namespace                     | `Pod hostPID`                        |
| Minimize sharing host IPC namespace                            | `Pod hostIPC`                        |
| Minimize containers with added Linux capabilities              | `Container capabilities.add`         |
| Minimize containers with allowPrivilegeEscalation              | `Container allowPrivilegeEscalation` |
| Ensure seccomp profile is RuntimeDefault                       | `Pod` and `container seccompProfile` |
| Ensure Service Account Tokens are mounted only where necessary | `Pod automountServiceAccountToken`   |

### Data freshness and limitations

* **Scan frequency**: Clusters are rebuilt at most once every 24 hours based on periodic disk snapshots. New clusters or unscanned nodes will not show inventory until their first scan. Short-lived nodes created and removed between scans may be missed entirely.
* **Supported runtime**: Only `containerd` (the default for EKS and AKS) is supported.
* **Unsupported architectures**: Amazon EKS Auto Mode nodes and AKS node pools using ephemeral OS disks are not supported.
* **Bottlerocket OS**: EKS nodes running Bottlerocket support inventory collection, but worker-node compliance checks are unavailable.

To resolve security findings, fix the source manifest, Helm chart, or container image and redeploy. If your environment requires real-time runtime protection, admission control prevention, or visibility into control-plane objects, you must deploy the Kubernetes Connector.
