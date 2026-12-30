# GCP Kubernetes Engine Clusters have Master authorized networks disabled

ID: posture/detection-rules-gcp-kubernetes-engine-clusters-have-master-authorized-networks-disabled
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Disabling master authorized networks on Google Kubernetes Engine (GKE) clusters allows untrusted IP addresses to access the Kubernetes master via HTTPS, posing a significant security risk. The Kubernetes master controls the entire cluster; unauthorized access can lead to complete cluster compromise and data breaches. GKE's master authorized networks feature restricts access to the master node to only trusted IP ranges, preventing unauthorized connections. Disabling this crucial security setting exposes the cluster to attacks from malicious actors leveraging untrusted IPs. Successful attacks could result in arbitrary code execution, data exfiltration, or complete control over the cluster's resources. A compromised GKE master grants attackers extensive control over the cluster, potentially impacting all workloads and data within. This could result in significant data loss, service disruptions, compliance violations, and reputational damage. Master authorized networks are a fundamental security best practice, providing a critical layer of defense against unauthorized access. To mitigate this misconfiguration, ensure master authorized networks are enabled on all GKE clusters. Configure the authorized networks to include only trusted IP ranges. Regularly review and update the authorized networks to reflect changes in your infrastructure and security posture.

## Response

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: Follow the below link for enabling Master authorized networks feature on kubernetes clusters, Link: https://cloud.google.com/kubernetes-engine/docs/how-to/authorized-networks#add
