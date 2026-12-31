# GCP Kubernetes Engine Clusters without any label information
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000109
FType: GCP Kubernetes Engine Clusters without any label information
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-without-any-label-information

## Description

Unlabeled Google Kubernetes Engine (GKE) clusters pose a significant security risk, hindering effective resource management and increasing the attack surface. These clusters lack essential metadata for identification and categorization, making it difficult to track, monitor, and manage access effectively. GKE clusters rely on labels for various functionalities, including resource allocation, access control, and cost management. Without labels, enforcing least privilege access becomes challenging, potentially allowing unauthorized access and actions within the cluster. This misconfiguration can lead to data breaches, unauthorized deployments, and compromised workloads. The impact of unlabeled GKE clusters includes difficulty in auditing, compliance failures, and increased operational complexity. Proper labeling enables efficient resource tracking, facilitates automation, and improves security posture by enabling fine-grained access controls based on labels. This best practice minimizes the risk of unauthorized access and improves overall security. To mitigate this misconfiguration, implement a mandatory labeling policy for all GKE clusters. Establish a standardized labeling convention, including environment, application, and team identifiers. Enforce this policy through automated checks and alerts, ensuring all new and existing clusters are appropriately labeled. Regularly review and update labels to maintain accuracy and relevance.

## Remediation

Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters From the list of clusters, choose the reported cluster Click on 'SHOW INFO PANEL' button Click on 'Add Label' Specify customized data for Key and Value Click on Save
