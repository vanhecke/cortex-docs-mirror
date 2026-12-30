# Azure Data Explorer cluster disk encryption is disabled

ID: posture/detection-rules-azure-data-explorer-cluster-disk-encryption-is-disabled
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Data Explorer clusters with disabled disk encryption pose a significant security risk, leaving sensitive data vulnerable to unauthorized access if the underlying storage is compromised. Azure Data Explorer clusters disk encryption setting controls encryption at rest for cluster data. Disabling this setting means data stored on the cluster's disks is not encrypted, increasing the risk of data breaches if the physical storage is accessed without authorization. Attackers could potentially gain access to sensitive data stored within the cluster. The impact of this misconfiguration is exposure of sensitive data stored within the cluster to unauthorized access, leading to potential data breaches, regulatory non-compliance, and reputational damage. Enabling disk encryption ensures data confidentiality even if the underlying storage is compromised. To mitigate this risk, ensure disk encryption is enabled for all Azure Data Explorer clusters. Regularly review the encryption settings for all clusters to ensure they remain enabled and properly configured. Implement strong access controls and monitoring to further enhance security.

## Response

To configure Disk encryption on existing Data Explorer cluster, follow below URL: https://learn.microsoft.com/en-us/azure/data-explorer/cluster-encryption-disk
