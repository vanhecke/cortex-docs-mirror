# GCP Kubernetes Engine Cluster Nodes have default Service account for Project access
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000116
FType: GCP Kubernetes Engine Cluster Nodes have default Service account for Project access
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-cluster-nodes-have-default-service-account-for-project-access

## Description

Default Kubernetes Engine cluster node service accounts grant excessive project access, increasing the risk of unauthorized actions and data breaches. This misconfiguration allows attackers to leverage elevated privileges within the project, potentially compromising sensitive data or resources. The Compute Engine default service account provides broad project-level access to Kubernetes Engine nodes. Restricting this access is crucial. Failure to use a least-privileged service account or limit the default account's scopes creates a significant attack surface. Attackers could exploit this to perform actions beyond the intended operational scope of the nodes. A compromised node with excessive permissions allows attackers to access and manipulate sensitive data, applications, and infrastructure. Using a least-privileged service account with only necessary scopes greatly reduces the impact of a potential compromise by limiting the scope of potential damage. Mitigate this misconfiguration by creating and assigning a dedicated service account with only the necessary 'roles' and 'permissions' for your Kubernetes Engine cluster nodes. Alternatively, if using the default service account, strictly limit its scopes to only those required for cluster operation. Regularly review and update these permissions to maintain a strong security posture.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: GCP Kubernetes Clusters Service account can be chosen only at the time of creation of clusters. So to fix this alert, create a new cluster with the least privileged Service account and then migrate all required cluster node data from the reported cluster to this new cluster. To create the cluster with new Service account which has privileges as you needed, perform following steps: Login to GCP Portal Click on 'CREATE CLUSTER' Choose required name/value for cluster fields Click on 'More' Choose 'Service account' which has the least privilege under Project access section, Instead of default 'Compute Engine default service account' NOTE: The Compute Engine default service account by default, has devstorage.read_only, logging.write, monitoring, service.management.readonly, servicecontrol, and trace.append privileges/scopes. You can configure a service account with more restrictive privileges and assign the same. Click on 'Create'
