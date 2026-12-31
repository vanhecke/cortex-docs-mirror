# AWS S3 Block Public Access Does Not Exist For This Account
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CSPM
Assets: AWS_ACCOUNT
Clouds: AWS
FID: 60001551
FType: AWS Account S3 Block Public Access settings do not exist
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/aws-s3-block-public-access-does-not-exist-for-this-account

## Description

Identifies AWS accounts that do not have S3 Block Public Access (BPA) existing at the account level. When these settings are missing, all buckets in that account are at risk of public exposure, data exfiltration, and destruction.
