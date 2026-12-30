# GCP Kubernetes cluster not in redundant zones

ID: posture/detection-rules-gcp-kubernetes-cluster-not-in-redundant-zones
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP Kubernetes clusters deployed in a single zone are vulnerable to regional outages, impacting application availability and potentially leading to data loss or service disruption. This misconfiguration increases the risk of a complete cluster failure if the single zone experiences an outage. Kubernetes clusters rely on the underlying GCP infrastructure for operation. Deploying a cluster in only one zone eliminates redundancy, creating a single point of failure. An outage in that zone would render the entire cluster inaccessible, potentially exposing applications and data to attackers if not properly protected. A single-zone deployment significantly reduces application availability and resilience. Maintaining a multi-zone deployment allows the cluster to continue operating even if one zone fails. This ensures high availability and business continuity, reducing the impact of infrastructure disruptions. To mitigate this risk, ensure all Kubernetes clusters are deployed across at least three zones within a region. This provides redundancy and fault tolerance, mitigating the impact of zonal outages.

## Response

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Add zones to your zonal cluster. Visit the Google Kubernetes Engine menu in GCP Console. Click the cluster's Edit button, which looks like a pencil. From the Additional zones section, select the desired zones. Click Save.
