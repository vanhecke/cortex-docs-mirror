# AWS Account does not have S3 Block Public Access enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_ACCOUNT
Clouds: AWS
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-account-does-not-have-s3-block-public-access-enabled

## Description

Identifies AWS accounts that do not have S3 Block Public Access (BPA) enabled at the account level. Disabling or deleting these settings puts all buckets in that account at risk of public exposure, data exfiltration, and destruction.

## Remediation

Manual steps: AWS Account - Enable Block Public Access for the account: Navigate to the Amazon S3 console. Select Account and organization settings. Under Block Public Access settings for this account, ensure that all settings are enabled to block all public access. CLI code: AWS Account - Enable Block Public Access for the account: Navigate to AWS homepage. Open Cloudshell. Run the following command: `aws s3control put-public-access-block --account-id {entity} \` `--public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,\` BlockPublicPolicy=true,RestrictPublicBuckets=true"`
