# GCP Kubernetes Engine cluster workload identity is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000512
FType: GCP Kubernetes Engine cluster workload identity is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-cluster-workload-identity-is-disabled

## Description

GCP Kubernetes Engine clusters lacking workload identity exhibit a significant security misconfiguration. Disabling this feature necessitates manual authentication methods for Kubernetes workloads, increasing the attack surface. Workload Identity provides a secure mechanism for Kubernetes pods to access Google Cloud services. Without it, service accounts rely on less secure methods like directly managing keys, increasing the risk of unauthorized access or key compromise if these keys are leaked or stolen. This exposes the cluster to potential data breaches and privilege escalation attacks. The impact of this misconfiguration is elevated risk of unauthorized access to GCP services. Compromised service account keys can grant attackers extensive control over resources. Implementing Workload Identity aligns with the principle of least privilege, ensuring only authorized workloads access necessary services. To mitigate this, enable Workload Identity on all GCP Kubernetes Engine clusters. Regularly rotate service account keys and enforce strong access control policies. Employ monitoring to detect suspicious activity related to service account usage.

## Remediation

Log in to GCP console Navigate to service 'Kubernetes Engine'(Left Panel) Select the reported cluster from the available list Under section 'Security', click on edit icon for 'Workload Identity' Click on the checkbox 'Enable Workload Identity' Ensure that the Workload Identity Namespace is set to the namespace of the GCP project containing the cluster, e.g: $PROJECT_ID.svc.id.goog Click on 'SAVE CHANGES' After enabling, go to tab 'NODES' To investigate each node pool, Click on 'Edit', In section 'Security', select the 'Enable GKE Metadata Server' checkbox Click on 'SAVE'
