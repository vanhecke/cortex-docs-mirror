# GCP Kubernetes cluster Shielded GKE Nodes feature disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000441
FType: GCP Kubernetes cluster Shielded GKE Nodes feature disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-shielded-gke-nodes-feature-disabled

## Description

GCP Kubernetes clusters lacking the Shielded GKE Nodes feature are vulnerable to attacks. Shielded GKE Nodes provide crucial protection against boot- or kernel-level malware by leveraging secure boot, integrity monitoring, and virtual machine (VM) shielding. Disabling this feature exposes Kubernetes nodes to compromise, potentially leading to data breaches, unauthorized access, and disruption of services. Attackers could exploit this misconfiguration to gain persistent access, even if the operating system is cleaned. The impact of this misconfiguration includes significant security risks, compromising the confidentiality, integrity, and availability of applications and data hosted within the cluster. Enabling Shielded GKE Nodes strengthens the cluster's security posture and reduces the attack surface. This best practice ensures that only trusted, verified software is loaded during the boot process. To mitigate this, ensure Shielded GKE Nodes is enabled for all Kubernetes clusters. Regularly review cluster configurations to detect any unintended changes or accidental disabling of the feature. For more details: https://cloud.google.com/kubernetes-engine/docs/how-to/shielded-gke-nodes

## Remediation

Log in to Google cloud console Navigate to Google Kubernetes Engine, click on 'Clusters' to get the list Browse the alerted cluster Click on the 'Edit' button on top From the drop-down for 'Shielded GKE Nodes' select 'Enable' Click on 'Save'
