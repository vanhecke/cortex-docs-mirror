# Multiple Active Access Keys Detected for a Single Identity

ID: posture/detection-rules-multiple-active-access-keys-detected-for-a-single-identity
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies identities that have multiple active access keys. Having multiple active access keys for a single identity increases the attack surface and the risk of credential compromise. Each additional key represents another credential that could be leaked, stolen, or misused. Best practice recommends maintaining only one active access key per identity at a time, rotating keys regularly, and promptly deactivating unused keys to minimize exposure.

## Response

AWS: AWS IAM User - Remove excess access keys and keep only one active GCP: Google Cloud IAM Service Account - Remove excess service account keys and keep only one active
