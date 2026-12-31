# Credential Not Rotated for More Than 90 Days Found
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CIEM
Assets: AWS_IAM_ACCESS_KEY; AWS_IAM_SERVICE_SPECIFIC_CREDENTIAL; EC2_KEY_PAIR; GCLOUD_STORAGE_HMAC_KEY; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT_KEY
Clouds: AWS; GCP
FID: 40005541
FType: Credential not rotated for more than 90 days found
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/credential-not-rotated-for-more-than-90-days-found

## Description

Identifies credentials that have not been rotated for more than 90 days. Long-lived credentials increase the risk of unauthorized access and credential compromise if leaked or exposed.
