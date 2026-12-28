---
description: >-
  Monitor Kubernetes inventory and compliance without deploying components in
  your clusters.
tags:
  - cortex-cloud
  - kspm
---

# Agentless Kubernetes security

### Overview

Agentless Kubernetes security provides fast, broad visibility into your Kubernetes clusters without deploying any components inside the cluster. Enabled at the cloud account level, Cortex uses read-only cloud provider APIs to continuously collect cluster inventory, evaluate compliance posture, and detect misconfigurations.

### Key benefits

* **Zero footprint**: No per-cluster installers or in-cluster software to manage.
* **Automatic discovery**: Existing and newly created clusters are automatically detected and continuously scanned.
* **Hybrid deployment**: You can mix both methods. Use agentless for broad coverage, and deploy the Kubernetes Connector only on clusters requiring deep, real-time protection. When a cluster has both, the Connector takes precedence to prevent duplicate data.
* **Centralized visibility**: All findings appear in the Unified Asset Inventory (UAI), Kubernetes Clusters page, and the KSPM Graph.

### Capabilities: Agentless vs. Kubernetes Connector

Agentless collection is ideal for broad visibility, but deep in-cluster intervention requires the Kubernetes Connector.

| Capability                             | Agentless Collection                                     | Kubernetes Connector                                 |
| -------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------- |
| Inventory & Compliance Posture         | Yes (via cloud API or disk scanning)                     | Yes                                                  |
| Vulnerability & Secret Scanning        | Yes (when correlated with external image scanning tools) | Yes                                                  |
| Admission Control Prevention           | No                                                       | Yes (Blocks non-compliant resources at admission)    |
| Real-Time Runtime Protection           | No                                                       | Yes (Detects and blocks malicious node activity)     |
| Deep Node-Level Scans (CIS Benchmarks) | No (Except via disk scan for private EKS/AKS)            | Yes (Evaluates local file permissions, mounts, etc.) |

### Requirements and platform rules

To use agentless collection, you must onboard an AWS, Google Cloud, or Azure account with the Kubernetes Security capability enabled. Other platforms (like vanilla Kubernetes, OpenShift, or Rancher) require the Kubernetes Connector.\
Platform-Specific Configurations:

* **Amazon EKS**: Must use EKS access entries for authentication. Private clusters are supported via agentless disk scanning (which yields a slightly reduced compliance scope).
* **Google Cloud GKE**: Must run Kubernetes v1.28 or later, with a DNS-based control plane endpoint enabled and accessible externally. _Note: Private GKE clusters require the Kubernetes Connector._
* **Microsoft Azure AKS**: Must have AKS-managed Microsoft Entra ID integration enabled. Private clusters are supported via agentless disk scanning.
* **Network Access**: If your cluster restricts API server access by IP (e.g., EKS `publicAccessCidrs`), you must add the Cortex ingress IP addresses for your region to the cluster's allowlist as `/32` CIDRs to prevent connection timeouts.
