# GCP Log bucket retention policy is not configured using bucket lock

ID: posture/detection-rules-gcp-log-bucket-retention-policy-is-not-configured-using-bucket-lock
Severity: Low
Type: Detection
MITRE: T1685.002 (T1685.002) (T1685.002)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP log buckets lacking a retention policy configured via bucket lock are vulnerable to data loss or unauthorized modification. This misconfiguration allows attackers to alter or delete log data, hindering incident response and forensic analysis. The Cloud Storage service's bucket lock feature enforces data retention policies. Without this, attackers could modify or delete logs, obscuring their malicious activity and impeding investigations. Compromised credentials or a misconfigured application could easily lead to the deletion of crucial audit trails, making it difficult to understand and respond to security incidents. Such a misconfiguration significantly impacts incident response and compliance efforts. Loss of log data prevents security teams from identifying and responding to threats effectively. Additionally, it undermines compliance with regulations requiring data retention for auditing purposes. Bucket lock ensures that log data is preserved, even if the system is compromised, aiding in incident investigations and meeting regulatory requirements. Implement bucket lock on all GCP log buckets to establish an immutable retention policy. Regularly audit bucket configurations to confirm retention policies are appropriately locked. Consider establishing separate log buckets with stringent access controls and strong retention policies to improve security posture and simplify log management.

## Response

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: To set a retention policy on a bucket, please refer to the URL given below: https://cloud.google.com/storage/docs/using-bucket-lock#set-policy To lock a bucket, please refer to the URL given below: https://cloud.google.com/storage/docs/using-bucket-lock#lock-bucket
