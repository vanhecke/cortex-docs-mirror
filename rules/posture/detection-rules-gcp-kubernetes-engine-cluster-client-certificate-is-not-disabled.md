# GCP Kubernetes Engine Cluster Client Certificate is not disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000117
FType: GCP Kubernetes Engine Cluster Client Certificate is not disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-cluster-client-certificate-is-not-disabled

## Description

Unnecessary client certificate authentication in Google Kubernetes Engine (GKE) clusters presents a security risk. Enabling client certificate authentication introduces complexity and potential misconfigurations, increasing the attack surface. GKE manages authentication effectively using OpenID Connect tokens. Client certificates require additional management for key generation, distribution, and rotation. Failure to properly manage these certificates can lead to unauthorized access if compromised or mismanaged certificates are used. This bypasses the secure and streamlined OpenID Connect authentication process. The impact of this misconfiguration is increased complexity, potential for unauthorized access, and a larger attack surface due to the added management overhead of certificates. Disabling client certificate authentication simplifies the authentication process, reduces the attack surface, and aligns with GKE's recommended best practices for secure cluster management. To mitigate this, ensure client certificate authentication is disabled for all GKE clusters. Utilize and rely on the default and secure OpenID Connect authentication method provided by GKE. Regularly review cluster configurations to ensure this setting remains disabled and to maintain a streamlined and secure authentication system.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: GCP Kubernetes Clusters Client Certificate can be disabled only at the time of the creation of clusters. So to fix this alert, create a new cluster with Client Certificate disabled and then migrate all required cluster data or containers from the reported cluster to this new cluster. To create the cluster with Client Certificate disabled, perform the following steps: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Click on 'Clusters' (Left Panel) On page 'Kubernetes clusters', click on 'CREATE' Select the type of cluster by clicking on the 'CONFIGURE' button Select 'Security' tab (Left Panel) Under the 'Legacy security options' section, ensure 'Issue a client certificate' is not set Provide all required cluster data or containers from the reported cluster to this new cluster Click on 'CREATE' to create a new cluster Once the cluster is created, delete the alerted cluster to resolve the alert
