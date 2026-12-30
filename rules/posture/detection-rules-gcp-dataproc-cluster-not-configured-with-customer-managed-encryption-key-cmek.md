# GCP Dataproc Cluster not configured with Customer-Managed Encryption Key (CMEK)

ID: posture/detection-rules-gcp-dataproc-cluster-not-configured-with-customer-managed-encryption-key-cmek
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Dataproc clusters lacking Customer-Managed Encryption Keys (CMEK) pose a significant data breach risk. Unencrypted data stored on persistent disks associated with Compute Engine Virtual Machines and in Cloud Storage staging buckets is vulnerable to unauthorized access. GCP Dataproc clusters utilize Compute Engine Virtual Machines and Cloud Storage for data storage during operations. Without CMEK, data remains at rest unencrypted, increasing the likelihood of data exfiltration or modification if the underlying infrastructure is compromised. Attackers gaining access to these resources could steal sensitive information or disrupt operations. A misconfiguration exposing unencrypted data can lead to severe data breaches, regulatory fines, and reputational damage. Using CMEK provides stronger data protection at rest, giving organizations more granular control over encryption keys and enhancing data security posture. Implement CMEK for all Dataproc clusters. Ensure all persistent disks associated with Compute Engine Virtual Machines and Cloud Storage buckets used by Dataproc are encrypted with customer-managed keys. Regularly audit cluster configurations to verify CMEK usage and promptly remediate any misconfigurations.

## Response

Currently, it is not possible to update the encryption key for a GCP Dataproc Cluster. It is recommended to create a new cluster with appropriate CMEK and migrate all workloads from the old cluster to the new cluster. To configure encryption key for GCP Dataproc Cluster while creation, please refer to the URL given below: https://cloud.google.com/dataproc/docs/concepts/configuring-clusters/customer-managed-encryption#use_cmek_with_cluster_data
