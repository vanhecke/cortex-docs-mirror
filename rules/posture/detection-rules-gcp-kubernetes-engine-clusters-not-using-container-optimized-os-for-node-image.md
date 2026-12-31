# GCP Kubernetes Engine Clusters not using Container-Optimized OS for Node image
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000112
FType: GCP Kubernetes Engine Clusters not using Container-Optimized OS for Node image
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-not-using-container-optimized-os-for-node-image

## Description

Google Kubernetes Engine clusters lacking Container-Optimized OS node images present a significant security risk. Using non-container-optimized images increases the attack surface due to outdated kernels, missing security patches, and potential vulnerabilities in the underlying operating system. GKE clusters rely on Compute Engine VMs as nodes. Employing a non-container-optimized OS for these nodes exposes them to known vulnerabilities and exploits. Attackers could leverage these weaknesses to gain unauthorized access to the cluster, potentially compromising workloads and sensitive data. Failure to use Container-Optimized OS leaves your infrastructure vulnerable to various threats. The impact of this misconfiguration includes increased risk of unauthorized access, data breaches, and service disruptions. Maintaining a secure Kubernetes environment is crucial for business continuity and data protection. Using Container-Optimized OS provides enhanced security, regular updates, and better stability, reducing the overall risk profile. To mitigate this, ensure GKE clusters utilize Container-Optimized OS images for their nodes.

## Remediation

Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters From the list of clusters, choose the reported cluster Under Node Pools, For Node image click on 'Change' Choose 'Container-Optimized OS (cos)' Click on Change
