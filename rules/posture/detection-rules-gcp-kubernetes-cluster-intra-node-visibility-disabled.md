# GCP Kubernetes cluster intra-node visibility disabled

ID: posture/detection-rules-gcp-kubernetes-cluster-intra-node-visibility-disabled
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Disabling intra-node visibility in Google Kubernetes Engine (GKE) clusters allows unauthorized network traffic between pods on the same node to go undetected. This exposes the cluster to lateral movement attacks and data breaches. The GKE intra-node visibility setting controls whether network traffic within a cluster node is monitored by Google Cloud Platform's network infrastructure. Disabling this feature prevents visibility into east-west traffic, hindering detection of malicious activity such as unauthorized data exfiltration or communication between compromised and healthy pods. Attackers can exploit this lack of visibility to move laterally within the cluster undetected. The impact of this misconfiguration is significant, potentially leading to data breaches, unauthorized access to sensitive information, and compromised workloads. Maintaining intra-node visibility is crucial for effective security monitoring, threat detection, and incident response. It ensures that all network traffic within the cluster is logged and analyzed, facilitating the identification of suspicious activities. To mitigate this risk, ensure intra-node visibility is enabled for all GKE clusters. Regularly review cluster configurations and network policies to confirm this setting remains active.

## Response

Upgrade your cluster to use Intranode Visibility. Visit the Google Kubernetes Engine menu in GCP Console. Click the cluster's Edit button, which looks like a pencil. Select Enabled under Intranode visibility. Click Save to modify the cluster.
