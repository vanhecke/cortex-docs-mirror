# GCP Kubernetes Engine Clusters have legacy compute engine metadata endpoints enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000260
FType: GCP Kubernetes Engine Clusters have legacy compute engine metadata endpoints enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-legacy-compute-engine-metadata-endpoints-enabled

## Description

Google Kubernetes Engine (GKE) clusters with legacy compute engine metadata endpoints enabled pose a significant security risk. These legacy endpoints expose sensitive instance metadata, potentially revealing credentials or configuration details accessible to workloads within the cluster. GKE utilizes instance metadata for node VM configuration. Legacy APIs, unlike the more secure v1 APIs, offer broader access to this metadata. An attacker exploiting this misconfiguration could gain unauthorized access to sensitive information, leading to data breaches, privilege escalation, or lateral movement within the cloud environment. The impact of this misconfiguration could be severe, ranging from data leaks to complete compromise of the GKE cluster. Disabling legacy APIs and using v1 APIs restricts access to sensitive information, limiting the potential attack surface and enhancing the overall security posture. This is a critical security best practice. To mitigate this risk, ensure all GKE clusters disable legacy compute engine metadata endpoints. Implement and enforce a policy requiring the use of the v1 metadata API for all GKE deployments. Regularly audit GKE clusters to identify and remediate any instances where this misconfiguration exists.

## Remediation

You can currently disable legacy metadata APIs only when creating a new cluster, or when adding a new node pool to an existing cluster. To fix this alert, create a new GKE cluster with legacy metadata APIs disabled, migrate all required data from the reported cluster to the newly created cluster before you delete the reported GKE cluster. To create new Kubernetes engine cluster with private node feature enabled, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on CREATE CLUSTER button Under the Node pools section, Click on the 'More node pool options' button On 'Edit node pool' window, For 'GCE instance metadata' click on 'Add metadata' Add 'disable-legacy-endpoints' as a metadata key and 'true' as a metadata value Click on 'Save' Click on 'Create' To delete reported Kubernetes engine cluster, perform the following: Login to GCP Portal Go to Kubernetes Engine (Left Panel) Select Kubernetes clusters Click on reported Kubernetes cluster Click on the DELETE button On 'Delete a cluster' popup dialog, Click on DELETE to confirm the deletion of the cluster.
