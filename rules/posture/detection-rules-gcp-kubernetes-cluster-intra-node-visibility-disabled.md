# GCP Kubernetes cluster intra-node visibility disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000265
FType: GCP Kubernetes cluster intra-node visibility disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-intra-node-visibility-disabled

## Description

Disabling intra-node visibility in Google Kubernetes Engine (GKE) clusters allows unauthorized network traffic between pods on the same node to go undetected. This exposes the cluster to lateral movement attacks and data breaches. The GKE intra-node visibility setting controls whether network traffic within a cluster node is monitored by Google Cloud Platform's network infrastructure. Disabling this feature prevents visibility into east-west traffic, hindering detection of malicious activity such as unauthorized data exfiltration or communication between compromised and healthy pods. Attackers can exploit this lack of visibility to move laterally within the cluster undetected. The impact of this misconfiguration is significant, potentially leading to data breaches, unauthorized access to sensitive information, and compromised workloads. Maintaining intra-node visibility is crucial for effective security monitoring, threat detection, and incident response. It ensures that all network traffic within the cluster is logged and analyzed, facilitating the identification of suspicious activities. To mitigate this risk, ensure intra-node visibility is enabled for all GKE clusters. Regularly review cluster configurations and network policies to confirm this setting remains active.

## Remediation

Upgrade your cluster to use Intranode Visibility. Visit the Google Kubernetes Engine menu in GCP Console. Click the cluster's Edit button, which looks like a pencil. Select Enabled under Intranode visibility. Click Save to modify the cluster.
