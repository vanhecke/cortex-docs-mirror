# Sensitive MongoDB Atlas Cluster Without Automatic Backups

ID: posture/detection-rules-sensitive-mongodb-atlas-cluster-without-automatic-backups
Severity: Medium
Type: Detection
MITRE: T1485 (T1485) (T1485)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This rule detects MongoDB Atlas clusters that store sensitive data while cloud backup is disabled. Without automated snapshots the data held by the cluster cannot be restored after accidental deletion, corruption, or a ransomware event. Many compliance standards additionally require automatic backups for every asset that holds sensitive or business-critical data.

## Response

Manual steps: MongoDB Atlas Cluster - Enable Cloud Backup for the MongoDB Atlas Cluster: Sign in to MongoDB Atlas and select the project that contains the cluster {entity}. In the Database view, locate the cluster and click Edit Configuration. Open the Backup section and turn on Cloud Backup. Optionally enable Continuous Cloud Backup to allow point-in-time restores. Review the snapshot schedule and retention policy so that it satisfies your recovery objectives, then click Review Changes and apply them. MongoDB Atlas Cluster - Remove Sensitive Data from the MongoDB Atlas Cluster: Sign in to MongoDB Atlas and select the project that contains the cluster {entity}. Open the cluster and click Browse Collections to review the databases and collections it stores. Identify the collections that hold sensitive data. Use the Evidence section of this issue in Cortex to get insights on the sensitive data. Delete, redact, or mask the sensitive documents, or drop the collection entirely if it is no longer needed.
