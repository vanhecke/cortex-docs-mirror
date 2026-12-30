# HMAC Key is Associated with Service Account with Storage Admin Permissions

ID: posture/detection-rules-hmac-key-is-associated-with-service-account-with-storage-admin-permissions
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies HMAC keys associated with service accounts that have storage admin permissions. HMAC keys provide S3-compatible access to Google Cloud Storage, bypassing standard GCP IAM authentication flows. When the associated service account has elevated storage permissions, a compromised HMAC key could allow an adversary to read, modify, or delete data across storage buckets, significantly increasing the blast radius of a potential breach.

## Response

GCP: GCLOUD Storage HMAC Key - Delete the HMAC key, Reduce storage permissions from the service account
