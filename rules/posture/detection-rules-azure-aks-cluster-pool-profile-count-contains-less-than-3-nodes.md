# Azure AKS cluster pool profile count contains less than 3 nodes
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KUBERNETES_CLUSTER
Clouds: AZURE
FID: 60000284
FType: Azure AKS cluster pool profile count contains less than 3 nodes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-aks-cluster-pool-profile-count-contains-less-than-3-nodes

## Description

Azure Kubernetes Service (AKS) clusters with fewer than three nodes in a node pool profile present a significant availability risk. A smaller node pool reduces resilience, increasing the likelihood of downtime during upgrades or node failures. This misconfiguration leaves the cluster vulnerable to service disruptions. AKS node pools manage the worker nodes that execute application workloads. Maintaining at least three nodes ensures high availability; if one node fails, the remaining two continue to operate. Fewer nodes increase the impact of a single node failure, potentially leading to application unavailability and impacting business operations. An attacker exploiting a node's vulnerability could cripple the entire cluster if only two nodes exist. The impact of this misconfiguration is service interruption and potential data loss. High availability is crucial for many applications; a cluster with fewer than three nodes significantly increases the risk of downtime during planned maintenance or unexpected failures. Maintaining sufficient nodes provides redundancy, enabling planned upgrades and mitigating the impact of unforeseen events. To mitigate this risk, ensure all AKS cluster node pools have a minimum of three nodes. Regularly review and adjust node pool sizes based on application requirements and anticipated workloads. Implement automated scaling to dynamically adjust the number of nodes to handle fluctuating demands while maintaining the minimum node count.

## Remediation

Manual steps: Azure Kubernetes Cluster - Manual remediation steps: To scale AKS cluster node pool nodes count, follow below URL: https://learn.microsoft.com/en-gb/azure/aks/scale-cluster?tabs=azure-cli
