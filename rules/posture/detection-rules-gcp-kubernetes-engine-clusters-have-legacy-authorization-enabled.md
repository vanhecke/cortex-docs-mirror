# GCP Kubernetes Engine Clusters have Legacy Authorization enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000111
FType: GCP Kubernetes Engine Clusters have Legacy Authorization enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-legacy-authorization-enabled

## Description

GCP Kubernetes Engine clusters with legacy authorization enabled pose a significant security risk due to overly permissive access controls. This misconfiguration grants broad, static permissions to all cluster users, bypassing the granular control offered by Role-Based Access Control (RBAC). The Kubernetes Engine's legacy authorizer provides extensive, predefined permissions to every user within the cluster. Disabling this setting allows for the implementation of RBAC, enabling fine-grained control over user access based on their roles and responsibilities. Failure to disable legacy authorization increases the attack surface, making unauthorized access and data breaches more likely. Exploiting this misconfiguration could lead to unauthorized access to sensitive data and resources within the Kubernetes cluster, potentially resulting in data exfiltration, application compromise, and disruption of services. Maintaining the legacy authorization setting significantly increases the potential impact of any compromised user credentials. To mitigate this risk, immediately disable the legacy authorization setting on all GCP Kubernetes Engine clusters. Then, implement a comprehensive RBAC strategy, defining roles with strictly necessary 'cluster-admin', 'cluster-reader' and 'cluster-viewer' permissions and assigning them to users or groups based on their job functions. Regularly review and update RBAC configurations to maintain least privilege access.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters From the list of clusters, choose the reported cluster Under 'Security', click on edit button (Pencil Icon) for Legacy authorization Uncheck 'Enable legacy authorization' checkbox Click on Save Changes
