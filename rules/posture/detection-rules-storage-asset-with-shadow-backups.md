# Storage Asset with Shadow Backups

ID: posture/detection-rules-storage-asset-with-shadow-backups
Severity: Medium
Type: Detection
MITRE: T1537 (T1537) (T1537)
Tactics: TA0010 (TA0010) (TA0010)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects backup files (e.g., database dumps, .sql copies), Shadow backups stored in forgotten or misconfigured storage assets pose a significant risk to sensitive data, as a prime target for data exfiltration attacks.

## Response

Manual steps: Azure Storage Account - Remove the Shadow Backups from the Storage Account: Navigate to the Azure portal and open the Storage Account dashboard. Select the storage account {entity}. Review the objects stored in the Storage Account and identify the shadow backups. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete any uneeded backups. S3 Bucket - Remove the Shadow Backups from the S3 Bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Review the objects stored in the Bucket and identify the shadow backups. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete any uneeded backups. EBS Volume - Remove the Shadow Backups from the EBS Volume: Navigate to the Amazon EC2 console and open the Volumes page under Elastic Block Store. Select the volume {entity} and attach or mount it to an instance to inspect its contents (or use an existing attachment). Review the files stored on the volume and identify the shadow backups (e.g., database dumps, .sql copies). Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete any unneeded backup files from the volume. Google Cloud Storage Bucket - Remove Sensitive Data from the Bucket: Navigate to the Google Cloud Storage console. Select the bucket {entity}. Review the objects stored in the Bucket and identify the shadow backups. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete any uneeded backups.
