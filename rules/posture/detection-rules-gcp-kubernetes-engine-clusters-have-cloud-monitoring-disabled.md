# GCP Kubernetes Engine Clusters have Cloud Monitoring disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000107
FType: GCP Kubernetes Engine Clusters have Cloud Monitoring disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-have-cloud-monitoring-disabled

## Description

Kubernetes Engine clusters lacking Cloud Monitoring are susceptible to undetected misconfigurations and operational issues. This leaves the cluster vulnerable to attacks and performance degradation, hindering rapid response to security incidents and operational problems. The Google Kubernetes Engine (GKE) service provides Cloud Monitoring, a crucial component for observing cluster health and performance. Disabling this feature prevents proactive detection of anomalies, such as unauthorized access attempts or resource exhaustion. Without monitoring, attackers could exploit misconfigurations or vulnerabilities undetected, leading to data breaches, service disruptions, and compliance violations. The impact of this misconfiguration includes compromised cluster security, operational inefficiencies, and difficulty in incident response. Real-time monitoring provides crucial insights into cluster activity, enabling prompt remediation of issues before they escalate. Proactive monitoring is essential for maintaining a secure and high-performing Kubernetes environment. To mitigate this risk, ensure Cloud Monitoring is enabled for all GKE clusters. Regularly review the monitoring dashboards and alerts to promptly identify and address potential issues. Implement robust logging and alerting mechanisms to gain visibility into cluster events and security posture.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Login to GCP Portal Go to 'Kubernetes Engine' (Left Panel) Select 'Clusters' From the list of clusters, click on the reported cluster Under 'Features', click on the edit button (pencil icon) in front of 'Cloud Monitoring' In the 'Edit Cloud Monitoring' dialog, enable the 'Enable Cloud Monitoring' checkbox Click on 'Save Changes'
