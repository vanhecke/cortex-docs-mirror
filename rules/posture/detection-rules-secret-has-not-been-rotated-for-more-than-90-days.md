# Secret Has Not Been Rotated for More Than 90 Days
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ACCESS_KEY; AWS_IAM_SERVICE_SPECIFIC_CREDENTIAL; AWS_SECRETS_MANAGER_SECRET; EC2_KEY_PAIR; GCLOUD_STORAGE_HMAC_KEY; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT_KEY
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/secret-has-not-been-rotated-for-more-than-90-days

## Description

Identifies secrets and credentials that have not been rotated for more than 90 days. Failing to rotate secrets and credentials regularly increases the risk of credential compromise, as long-lived credentials provide a wider window of opportunity for adversaries to discover and exploit them. Regular rotation limits the lifespan of any potentially compromised credential, reducing the blast radius and ensuring that stale or forgotten credentials do not remain active indefinitely.

## Remediation

AWS: AWS IAM Access Key - Rotate the access key AWS IAM Service Specific Credential - Rotate the service-specific credential AWS Secrets Manager Secret - Rotate the secret EC2 Key Pair - Rotate the EC2 key pair GCP: Google Cloud IAM Service Account Key - Rotate the service account key GCLOUD Storage HMAC Key - Rotate the HMAC key
