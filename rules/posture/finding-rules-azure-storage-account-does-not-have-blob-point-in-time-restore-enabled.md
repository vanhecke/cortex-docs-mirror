# Azure Storage Account Does Not Have Blob Point-in-Time Restore Enabled

ID: posture/finding-rules-azure-storage-account-does-not-have-blob-point-in-time-restore-enabled
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Blob point-in-time restore (PITR) lets you restore block blob data to an earlier state, providing continuous protection against accidental writes, deletes, corruption, or ransomware. Without PITR enabled, there is no built-in point-in-time recovery path for blob data, so an accidental or malicious change can result in irreversible data loss.
