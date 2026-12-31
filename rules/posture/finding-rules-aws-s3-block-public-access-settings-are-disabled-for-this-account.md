# AWS S3 Block Public Access Settings Are Disabled For This Account
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: CSPM
Assets: AWS_ACCOUNT
Clouds: AWS
FID: 60001545
FType: AWS Account does not have S3 Block Public Access Enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/aws-s3-block-public-access-settings-are-disabled-for-this-account

## Description

Identifies AWS accounts that have S3 Block Public Access (BPA) disabled at the account level. Disabling these settings puts all buckets in that account at risk of public exposure, data exfiltration, and destruction.
