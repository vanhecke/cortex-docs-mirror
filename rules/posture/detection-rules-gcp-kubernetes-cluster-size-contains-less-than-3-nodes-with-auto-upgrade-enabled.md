# GCP Kubernetes cluster size contains less than 3 nodes with auto upgrade enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000268
FType: GCP Kubernetes cluster size contains less than 3 nodes with auto upgrade enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-size-contains-less-than-3-nodes-with-auto-upgrade-enabled

## Description

Google Kubernetes Engine (GKE) clusters with less than 3 nodes increases the risk of cluster downtime and potential service disruptions. Smaller clusters lack redundancy; if one node fails, it can lead to application unavailability. This significantly impacts application availability and business continuity. GKE clusters require a minimum of three nodes for high availability and seamless upgrades. Auto-upgrade, while beneficial, amplifies the risk with fewer nodes as a single node failure during an upgrade can halt the entire cluster update process, leading to service outages and potential security breaches due to prolonged exposure of outdated software versions. The impact of this misconfiguration includes application downtime, data loss, and potential security vulnerabilities from delayed patching. Maintaining at least three nodes ensures redundancy, preventing service interruption during upgrades or node failures. This also provides resilience against unexpected events. To mitigate this risk, ensure all GKE clusters have a minimum of three nodes. Regularly review cluster node counts, adding nodes proactively if needed. Disable auto-upgrade if fewer than three nodes exist, and ensure sufficient resources are available to support the cluster's workload and future scaling needs.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Resize your cluster. Visit the Google Kubernetes Engine menu in GCP Console. Click the cluster's Edit button, which looks like a pencil. In the Node pools section, expand the disclosure arrow for the node pool you want to change, and change the value of the Current size field to the desired value, then click Save. Repeat for each node pool as needed. Click Save to exit the cluster modification screen.
