# Azure Storage Account Does Not Have Blob Versioning Enabled

ID: posture/finding-rules-azure-storage-account-does-not-have-blob-versioning-enabled
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Blob versioning automatically retains previous versions of a blob whenever it is overwritten or deleted, allowing the prior state to be restored on demand. Without versioning, every overwrite or delete is destructive and irreversible: an accidental change, a misconfigured deployment, or a ransomware event can permanently destroy data with no built-in path to recovery. As a security and data-protection best practice, enable blob versioning on all Azure Storage Accounts that hold mutable or business-critical blob data.
