# Secret is active but unused

ID: posture/detection-rules-secret-is-active-but-unused
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies secrets and credentials that are active but have not been used for an extended period (90 days for most secret types, 180 days for EC2 key pairs). Active secrets and credentials that remain unused for extended periods represent an unnecessary attack surface. If compromised, an adversary could leverage these dormant credentials to gain unauthorized access to the environment. Following the principle of least privilege, unused secrets should be deactivated or deleted to minimize the risk of credential abuse and reduce the blast radius of a potential compromise.

## Response

AWS: AWS Secrets Manager Secret - Deactivate or delete the unused secret AWS IAM Access Key - Deactivate or delete the unused access key AWS IAM Service Specific Credential - Deactivate or delete the unused service-specific credential EC2 Key Pair - Delete the unused EC2 key pair GCP: Google Cloud IAM Service Account Key - Disable or delete the unused service account key GCLOUD Storage HMAC Key - Deactivate or delete the unused HMAC key
