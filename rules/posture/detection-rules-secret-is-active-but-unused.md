# Secret is active but unused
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
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/secret-is-active-but-unused

## Description

Identifies secrets and credentials that are active but have not been used for an extended period (90 days for most secret types, 180 days for EC2 key pairs). Active secrets and credentials that remain unused for extended periods represent an unnecessary attack surface. If compromised, an adversary could leverage these dormant credentials to gain unauthorized access to the environment. Following the principle of least privilege, unused secrets should be deactivated or deleted to minimize the risk of credential abuse and reduce the blast radius of a potential compromise.

## Remediation

AWS: AWS Secrets Manager Secret - Deactivate or delete the unused secret AWS IAM Access Key - Deactivate or delete the unused access key AWS IAM Service Specific Credential - Deactivate or delete the unused service-specific credential EC2 Key Pair - Delete the unused EC2 key pair GCP: Google Cloud IAM Service Account Key - Disable or delete the unused service account key GCLOUD Storage HMAC Key - Deactivate or delete the unused HMAC key
