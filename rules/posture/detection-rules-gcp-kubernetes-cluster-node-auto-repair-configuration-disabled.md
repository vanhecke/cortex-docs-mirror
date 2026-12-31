# GCP Kubernetes cluster node auto-repair configuration disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000442
FType: GCP Kubernetes cluster node auto-repair configuration disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-node-auto-repair-configuration-disabled

## Description

Disabling auto-repair on Google Kubernetes Engine (GKE) clusters leaves nodes vulnerable to prolonged outages, impacting application availability and potentially exposing sensitive data. GKE's node auto-repair regularly checks node health. Disabling this feature prevents automatic remediation of unhealthy nodes. Compromised or malfunctioning nodes could remain active, creating a persistent attack surface. Attackers might exploit these unhealthy nodes to gain unauthorized access or disrupt services. A compromised or malfunctioning node could lead to data breaches, service disruptions, and reputational damage. Maintaining node auto-repair ensures the cluster remains resilient and promptly addresses issues, minimizing downtime and security risks. Enabling auto-repair is a crucial step in proactive security management. Enable the node auto-repair feature for all GKE clusters. Regularly review cluster health and logs. Implement robust monitoring and alerting to immediately identify and respond to any node failures.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Log in to Google cloud console Navigate to Google Kubernetes Engine, click on 'Clusters' to get the list Click on the alerted cluster and go to section 'Node pools' Click on a node pool to ensure 'Auto repair' is enabled in the 'Management' section To modify click on the 'Edit' button at the top To enable the configuration click on the check box against 'Enable auto-repair' Click on 'Save' Repeat Step 4-7 for each node pool associated with the reported cluster
