# GCP Kubernetes Engine Clusters have Network policy disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000113
FType: GCP Kubernetes Engine Clusters have Network policy disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-network-policy-disabled

## Description

Disabling network policies on Google Kubernetes Engine (GKE) clusters exposes workloads to unauthorized network access, leading to potential data breaches and service disruptions. GKE clusters rely on network policies to control communication between pods within namespaces. Without enabled network policies, pods can freely communicate with each other and external entities, regardless of security configurations. This misconfiguration allows attackers to easily move laterally within the cluster, exploiting vulnerabilities in less-secure pods to compromise more sensitive ones. The impact of this misconfiguration includes unauthorized data exfiltration, service disruptions caused by malicious actors, and potential compliance violations. Enforcing network policies is crucial for implementing the principle of least privilege and minimizing the blast radius of a potential compromise. Strong network segmentation prevents lateral movement and reduces the overall attack surface. To mitigate this risk, ensure network policies are enabled on all GKE namespaces. Regularly review and update network policies to reflect evolving security needs. Employ strong access controls to prevent unauthorized modifications to network policy configurations.

## Remediation

Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters From the list of clusters, choose the reported cluster Under 'Networking', Click on EDIT button for 'Calico Kubernetes Network policy' Select 'Enable Calico Kubernetes network policy for control plane' Click on Save Repeat Step 5 and Select 'Enable Calico Kubernetes network policy for nodes' Click on Save
