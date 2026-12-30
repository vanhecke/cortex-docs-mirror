# GCP GKE cluster node boot disk not encrypted with CMEK

ID: posture/detection-rules-gcp-gke-cluster-node-boot-disk-not-encrypted-with-cmek
Severity: Medium
Type: Detection
MITRE: T1486 (T1486) (T1486)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GKE clusters lacking customer-managed encryption keys (CMEK) for node boot disks present a significant security risk. These disks contain sensitive Kubernetes node system files. GKE's default encryption uses Google-managed keys, offering less control and potentially hindering compliance. Untrusted actors gaining access to unencrypted boot disks could compromise the entire cluster, leading to data breaches or unauthorized modifications. This misconfiguration exposes sensitive data and weakens the overall cluster security posture. Unencrypted node boot disks increase the risk of data breaches and unauthorized access. Maintaining control over encryption keys via CMEK is critical for regulatory compliance and robust security. It minimizes the impact of potential key compromises, offering a more secure solution compared to default Google-managed keys. To mitigate this, encrypt all GKE cluster node boot disks using CMEK. Ensure proper key management practices, including regular rotation and access control restrictions, are followed.

## Response

Manual steps: Google Kubernetes Engine Container Cluster - Manual remediation steps: The KMS key used for node boot disk encryption for existing GKE clusters/cluster nodes cannot be changed. For standard clusters: Either create a new standard cluster with node boot disk encryption using CMEK or add new node pools with disk encryption using CMEK to an existing standard cluster while removing older node pools which do not have node boot disk CMEK configured. To encrypt GKE standard cluster node boot disks using CMEK, please refer to the URLs given below: https://cloud.google.com/kubernetes-engine/docs/how-to/using-cmek#boot-disks For autopilot clusters: Autopilot cluster node boot disk encryption cannot be updated for existing autopilot clusters. To create a new autopilot cluster with CMEK protected node boot disk, please refer to the URLs given below: https://cloud.google.com/kubernetes-engine/docs/how-to/using-cmek#create_a_cluster_with_a_cmek-protected_node_boot_disk
