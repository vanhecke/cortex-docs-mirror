# GCP Kubernetes Engine Clusters have Alias IP disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000114
FType: GCP Kubernetes Engine Clusters have Alias IP disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-alias-ip-disabled

## Description

Disabling Alias IP on Google Kubernetes Engine (GKE) clusters exposes them to IP address spoofing attacks. GKE clusters rely on Alias IPs for source IP address verification during egress traffic. Disabling this feature prevents anti-spoofing checks, allowing attackers to forge source IPs and potentially evade network security controls. This opens the cluster to various attacks, including data exfiltration and unauthorized access to internal resources. Untrusted IPs can easily bypass security measures leading to a compromise. The impact of this misconfiguration includes the potential for data breaches, denial-of-service attacks, and unauthorized access to sensitive data within the GKE cluster. Enabling Alias IPs ensures that all egress traffic originates from a known, trusted IP range, enhancing network security and improving the overall security posture. To mitigate this risk, explicitly enable Alias IP for all GKE clusters. Regularly audit cluster configurations to ensure this setting remains enabled.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: GCP Kubernetes Clusters Alias IP can be enabled only at the time of creation of clusters. So to fix this alert, create a new cluster with Alias IP enabled and then migrate all required cluster data or containers from the reported cluster to this new cluster. To create the cluster with Alias IP enabled, perform following steps: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on 'CREATE CLUSTER' button Configure your cluster and click on 'More' From the 'VPC-native (using alias IP)' drop-down menu, select 'Enabled'. New menu items appear From 'Automatically create secondary ranges' drop-down menu, select 'Enabled' Configure the 'Network', 'Node subnet', 'Node address range', 'Container address range', and 'Service address range' as needed Click on Create
