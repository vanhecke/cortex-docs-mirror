# AWS S3 bucket is not configured with MFA Delete
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000304
FType: AWS S3 bucket is not configured with MFA Delete
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-is-not-configured-with-mfa-delete

## Description

AWS S3 buckets lacking MFA Delete are susceptible to accidental or malicious data deletion. The AWS S3 service allows versioning of objects, providing a mechanism for recovery from accidental deletions. However, without MFA Delete enabled, anyone with sufficient permissions can permanently delete object versions, bypassing versioning protection. This misconfiguration leaves data vulnerable to unauthorized removal or data breaches. An attacker could exploit this to permanently delete sensitive information. Compromised credentials or unintended actions could lead to irreversible data loss. MFA Delete adds a crucial second layer of authentication, significantly reducing the risk of accidental or malicious object deletion. Implementing this best practice ensures data integrity and minimizes the impact of compromised credentials. Enable MFA Delete on all versioned S3 buckets. Regularly audit bucket configurations to ensure MFA Delete remains enabled. Consider implementing least privilege access controls and robust access logging to further enhance security.

## Remediation

Using console you can enable versioning on the bucket but you cannot enable MFA delete. You can do it via only with the AWS CLI: aws s3api put-bucket-versioning --bucket <BUCKET_NAME> --versioning-configuration Status=Enabled,MFADelete=Enabled --mfa "<MFA_SERIAL_NUMBER> <MFA_CODE>" NOTE: The bucket owner, the AWS account that created the bucket (root account), and all authorized IAM users can enable versioning, but only the bucket owner (root account) can enable MFA Delete. Successful execution will enable the S3 bucket versioning and MFA delete on the bucket.
