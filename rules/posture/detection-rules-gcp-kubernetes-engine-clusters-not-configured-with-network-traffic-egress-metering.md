# GCP Kubernetes Engine Clusters not configured with network traffic egress metering
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000261
FType: GCP Kubernetes Engine Clusters not configured with network traffic egress metering
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-engine-clusters-not-configured-with-network-traffic-egress-metering

## Description

GKE clusters lacking network traffic egress metering are susceptible to uncontrolled data exfiltration and increased cloud operational costs. Network egress metering, enabled via a DaemonSet pod, monitors network traffic leaving the cluster by collecting data from the conntrack table and exporting metrics to a specified destination. Without this, organizations lack visibility into outbound network activity, potentially allowing malicious actors to exfiltrate sensitive data undetected. Unmetered egress also leads to unpredictable and potentially excessive cloud billing. The impact of this misconfiguration is a lack of crucial network traffic monitoring, resulting in security blind spots and financial unpredictability. Implementing egress metering provides comprehensive network visibility, facilitating quicker detection of malicious activity and enabling accurate cost tracking. This allows for better resource allocation and timely responses to security threats. To remediate this, enable network egress metering on all GKE clusters. Ensure a network metering agent is correctly deployed and configured to collect and export relevant metrics. Regularly review the exported metrics to monitor outbound traffic and identify any anomalies or potential security incidents.

## Remediation

Follow the below mentioned URL to enable GKE usage metering: https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-usage-metering#enabling
