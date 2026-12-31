# GCP Kubernetes Engine Clusters not configured with private nodes feature
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000258
FType: GCP Kubernetes Engine Clusters not configured with private nodes feature
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-not-configured-with-private-nodes-feature

## Description

GKE clusters lacking the private nodes feature expose master nodes and worker nodes to the public internet, increasing the risk of unauthorized access and compromise. The Google Kubernetes Engine (GKE) private nodes feature isolates cluster nodes from the public internet by removing public IP addresses. Without this, attackers can potentially scan for and exploit publicly exposed Kubernetes APIs or directly access worker nodes, leading to data breaches, unauthorized deployments, or complete cluster takeover. A misconfiguration exposing GKE nodes publicly increases the attack surface and exposes the cluster to various threats, including unauthorized access, malware injection, and data exfiltration. Implementing private nodes significantly reduces this risk by limiting network access to only trusted internal networks. To mitigate this, ensure all GKE clusters are configured with the private nodes feature enabled. Regularly scan for and remediate any clusters lacking this setting. Utilize network segmentation and least privilege access controls to further enhance security.

## Remediation

GCP Kubernetes private node feature can be enabled at the time of cluster creation. So to fix this alert, Create a new cluster with a private node feature enabled on it and migrate all required data from reported cluster to the newly created cluster and delete reported Kubernetes engine cluster. To create new Kubernetes engine cluster with private node feature enabled, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on CREATE CLUSTER button Click on 'Advanced options' Under the Networking section, Check the 'Enable VPC-native (using alias IP)' option Choose the required Network, Node subnet parameters From Network security, select the Private cluster check box. To create a master that is accessible from authorized external IP ranges, keep the 'Access master using its external IP address' checkbox selected. Set 'Master IP range' to as per your required IP range Click on 'Create' NOTE: When you create a private cluster, you must specify a /28 CIDR range for the VMs that run the Kubernetes master components. To delete reported Kubernetes engine cluster, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on reported Kubernetes cluster Click on the DELETE button On 'Delete a cluster' popup dialog, Click on DELETE to confirm the deletion of the cluster.
