# Service Account Has Multiple Active HMAC Keys
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: GCP
GenFinding: no
Tactic: TA0003 (TA0003)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-has-multiple-active-hmac-keys

## Description

Identifies GCP service accounts that have multiple active HMAC keys. Having multiple active HMAC keys for a single service account increases the attack surface and the risk of credential compromise. Each additional HMAC key represents another credential that could be leaked, stolen, or misused to access Google Cloud Storage resources. Best practice recommends maintaining only one active HMAC key per service account at a time, rotating keys regularly, and promptly deactivating unused keys to minimize exposure.

## Remediation

GCP: Google Cloud IAM Service Account - Remove excess HMAC keys and keep only one active
