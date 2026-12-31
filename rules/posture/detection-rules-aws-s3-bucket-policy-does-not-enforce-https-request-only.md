# AWS S3 bucket policy does not enforce HTTPS request only
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000690
FType: AWS S3 bucket policy does not enforce HTTPS request only
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-policy-does-not-enforce-https-request-only

## Description

Unencrypted communication with AWS S3 buckets exposes sensitive data to eavesdropping and manipulation via man-in-the-middle attacks. This misconfiguration allows attackers to intercept data transmitted via HTTP. AWS S3 buckets offer the ability to restrict access to HTTPS only. By default, S3 buckets may accept both HTTP and HTTPS requests. Failing to explicitly enforce HTTPS leaves data vulnerable to interception and modification during transit, potentially leading to data breaches and unauthorized access. A successful attack could result in data exfiltration, unauthorized modification of data, or complete compromise of sensitive information stored within the S3 bucket. Enforcing HTTPS is crucial for data confidentiality and integrity. It ensures all communication is encrypted, mitigating the risk of data breaches. To remediate this misconfiguration, explicitly configure the S3 bucket policy to deny all HTTP requests. Only allow access via HTTPS by configuring the bucket policy to permit only HTTPS requests. Regularly review and update bucket policies to ensure ongoing compliance with security best practices.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Log in to the AWS console Navigate to the S3 dashboard Choose the reported S3 bucket In the 'Permissions' tab, Click on 'Edit' under 'Bucket policy' To update S3 bucket policy to enforce HTTPS request only, follow the below URL: https://aws.amazon.com/premiumsupport/knowledge-center/s3-bucket-policy-for-config-rule/
