# GCP Kubernetes Engine Clusters have Alpha cluster feature enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000256
FType: GCP Kubernetes Engine Clusters have Alpha cluster feature enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-alpha-cluster-feature-enabled

## Description

GCP Kubernetes Engine clusters with alpha features enabled pose a significant security risk. Alpha features lack the stability and security updates of generally available (GA) releases. The Kubernetes Engine service allows enabling alpha features on clusters. Disabling alpha features ensures that clusters receive regular security patches and are covered by the service level agreement (SLA). Failure to follow this best practice exposes the cluster to known and unknown vulnerabilities, potentially leading to unauthorized access and data breaches. Exploiting a misconfiguration in an alpha cluster could result in complete compromise of the cluster, impacting all applications and data hosted within. Maintaining only GA features minimizes the attack surface and ensures consistent security posture. To mitigate this risk, disable all alpha features on production Kubernetes Engine clusters. Regularly review cluster configurations for any unexpected alpha feature activations. Prioritize using only GA features for production workloads to maintain security and stability.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: GCP Kubernetes Engine Clusters alpha feature cannot be disabled once it is created. So to resolve this alert, create a new cluster with the alpha feature disabled, then migrate all required cluster data from the reported cluster to this newly created cluster and delete reported Kubernetes engine cluster. To create new Kubernetes engine cluster with the alpha feature disabled, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on CREATE CLUSTER button Set new cluster parameters as per your requirement and make sure 'Enable Kubernetes alpha features in this cluster' is unchecked. Click on Save To delete reported Kubernetes engine cluster, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on reported Kubernetes cluster Click on the DELETE button On 'Delete a cluster' popup dialog, Click on DELETE to confirm the deletion of the cluster.
