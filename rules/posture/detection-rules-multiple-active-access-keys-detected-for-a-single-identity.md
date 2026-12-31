# Multiple Active Access Keys Detected for a Single Identity
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_USER; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0003 (TA0003)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/multiple-active-access-keys-detected-for-a-single-identity

## Description

Identifies identities that have multiple active access keys. Having multiple active access keys for a single identity increases the attack surface and the risk of credential compromise. Each additional key represents another credential that could be leaked, stolen, or misused. Best practice recommends maintaining only one active access key per identity at a time, rotating keys regularly, and promptly deactivating unused keys to minimize exposure.

## Remediation

AWS: AWS IAM User - Remove excess access keys and keep only one active GCP: Google Cloud IAM Service Account - Remove excess service account keys and keep only one active
