# Service Account Has Multiple Active HMAC Keys

ID: posture/detection-rules-service-account-has-multiple-active-hmac-keys
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies GCP service accounts that have multiple active HMAC keys. Having multiple active HMAC keys for a single service account increases the attack surface and the risk of credential compromise. Each additional HMAC key represents another credential that could be leaked, stolen, or misused to access Google Cloud Storage resources. Best practice recommends maintaining only one active HMAC key per service account at a time, rotating keys regularly, and promptly deactivating unused keys to minimize exposure.

## Response

GCP: Google Cloud IAM Service Account - Remove excess HMAC keys and keep only one active
