# GCP Kubernetes cluster Application-layer Secrets not encrypted
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000266
FType: GCP Kubernetes cluster Application-layer Secrets not encrypted
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-application-layer-secrets-not-encrypted

## Description

Unencrypted application-layer secrets in Google Kubernetes Engine (GKE) clusters pose a significant security risk, allowing unauthorized access to sensitive data if the etcd database is compromised. GKE clusters utilize etcd to store sensitive application secrets. Without application-layer encryption using Cloud KMS, these secrets are stored in plain text within etcd. A successful compromise of etcd, whether through a direct attack or an exploited misconfiguration elsewhere, would grant attackers immediate access to these sensitive secrets, potentially enabling lateral movement and data breaches. The impact of this misconfiguration is severe, potentially leading to data theft, unauthorized access to applications, and disruption of services. Enabling application-layer encryption ensures that even if etcd is compromised, the secrets remain encrypted and inaccessible without the correct Cloud KMS key. This significantly enhances the confidentiality and integrity of sensitive data stored within the cluster. To mitigate this risk, ensure that application-layer encryption is enabled for all GKE clusters. Regularly audit cluster configurations to verify that this setting remains enabled and properly configured. Implement strong access controls for Cloud KMS keys used for encryption to prevent unauthorized decryption.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: At this time, you cannot enable Application-layer Secrets Encryption for an existing cluster. Creating a new cluster with Application-layer Secrets Encryption. Go to the Kubernetes clusters page in the GCP Console and select CREATE CLUSTER. Click Advanced options. Check Enable Application-layer Secrets Encryption. Select a customer-managed key from the drop down menu, or create a new KMS key. When finished configuring options for the cluster, click Create.
