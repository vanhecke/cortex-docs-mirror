# GCP Kubernetes cluster not in redundant zones
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_KUBERNETES_ENGINE_CONTAINER_CLUSTER
Clouds: GCP
FID: 60000267
FType: GCP Kubernetes cluster not in redundant zones
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kubernetes-cluster-not-in-redundant-zones

## Description

GCP Kubernetes clusters deployed in a single zone are vulnerable to regional outages, impacting application availability and potentially leading to data loss or service disruption. This misconfiguration increases the risk of a complete cluster failure if the single zone experiences an outage. Kubernetes clusters rely on the underlying GCP infrastructure for operation. Deploying a cluster in only one zone eliminates redundancy, creating a single point of failure. An outage in that zone would render the entire cluster inaccessible, potentially exposing applications and data to attackers if not properly protected. A single-zone deployment significantly reduces application availability and resilience. Maintaining a multi-zone deployment allows the cluster to continue operating even if one zone fails. This ensures high availability and business continuity, reducing the impact of infrastructure disruptions. To mitigate this risk, ensure all Kubernetes clusters are deployed across at least three zones within a region. This provides redundancy and fault tolerance, mitigating the impact of zonal outages.

## Remediation

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Add zones to your zonal cluster. Visit the Google Kubernetes Engine menu in GCP Console. Click the cluster's Edit button, which looks like a pencil. From the Additional zones section, select the desired zones. Click Save.
