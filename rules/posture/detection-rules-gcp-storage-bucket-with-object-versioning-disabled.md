# GCP Storage bucket with object versioning disabled

ID: posture/detection-rules-gcp-storage-bucket-with-object-versioning-disabled
Severity: Medium
Type: Detection
MITRE: T1485 (T1485) (T1485)
Tactics: TA0040 (TA0040) (TA0040)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Storage buckets that do not have object versioning enabled present a significant misconfiguration, leading to potential irreversible data loss and integrity compromises for stored objects. This lack of protection can severely impact data recovery efforts. Object versioning is a crucial feature within storage services designed to maintain multiple variants of an object within the same bucket. Without this setting, any object deletion or overwrite is permanent, offering no built-in recovery mechanism. A misconfiguration here could enable attackers, once access is gained, to maliciously delete or corrupt critical data without leaving a recoverable trace, leading to data destruction or alteration. The impact of disabled object versioning includes severe data unavailability, operational disruptions, and potential compliance violations due to data loss. This misconfiguration makes recovery from accidental deletions, human error, or malicious attacks extremely difficult or impossible. Enabling object versioning serves as a fundamental data protection strategy, ensuring data durability and a robust rollback capability. To mitigate this risk, it is strongly recommended to enable object versioning on all storage buckets. This best practice ensures that every modification or deletion of an object is preserved as a new version, providing a complete history and the ability to restore to previous states, thereby enhancing data resilience and security posture.

## Response

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: Log in to the GCP console Navigate to the Cloud Storage Buckets page. Select 'Buckets' from the left panel Click on the reported bucket Go to the 'Protection' tab Under the 'Object versioning' section, select 'OBJECT VERSIONING OFF' In the 'Turn on object versioning' dialog, select the 'Add recommended lifecycle rules to manage version costs' checkbox if required. Click on 'CONFIRM'.
