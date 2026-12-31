# AWS S3 bucket encrypted with Customer Managed Key (CMK) is not enabled for regular rotation
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000833
FType: AWS S3 bucket encrypted with Customer Managed Key (CMK) is not enabled for regular rotation
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-encrypted-with-customer-managed-key-cmk-is-not-enabled-for-regular-rotation

## Description

AWS S3 buckets encrypted with Customer Managed Keys (CMKs) lacking regular rotation pose a significant security risk. Failure to rotate these keys extends the potential window of exposure for sensitive data should a compromise occur. AWS S3 utilizes CMKs to encrypt data at rest. However, if a CMK is compromised, an attacker could decrypt data stored within the bucket for an extended period if key rotation is not enabled. This lack of rotation increases the risk of data breaches and compliance violations. The impact of this misconfiguration includes prolonged exposure of sensitive data, potentially leading to data breaches, financial losses, reputational damage, and regulatory penalties. Regular CMK rotation mitigates this risk by limiting the impact of any compromise to a shorter timeframe. Implement a regular schedule for CMK rotation. Establish a process to automate key rotation and monitor for successful completion. Use strong key management practices, and regularly audit the CMK rotation configuration to ensure its effectiveness.

## Remediation

Manual steps: S3 Bucket - This issue identifies an Amazon S3 bucket that uses a Customer Managed Key (CMK) for encryption but does not have key rotation enabled. This can lead to prolonged exposure of sensitive data and potential compliance violations. Key rotation ensures that even if a key is compromised, the data remains secure with a new key: Log in to the AWS Console and navigate to the 'S3' service. Click on the S3 bucket reported in the alert. Click on the 'Properties' tab. Under the 'Default encryption' section, click on the KMS key link in 'Encryption key ARN'. Under the 'Key rotation' tab on the navigated KMS key window, Enable 'Automatically rotate this CMK every year'. Click on Save. Note: Carefully review and test these steps before implementing them in your environment. Enabling key rotation may impact existing applications or services that rely on the old key. Ensure you have appropriate backup and recovery procedures in place before making any changes. CLI code: S3 Bucket - This command enables automatic key rotation for the KMS key identified by the provided key ID. This ensures that the key is rotated periodically, reducing the risk of data exposure if the key is compromised: aws kms enable-key-rotation --key-id ${entity} --region ${entity} Terraform code: S3 Bucket - This code will enable automatic key rotation for the KMS key used by the S3 bucket: resource "aws_kms_key" "s3_bucket_kms_key" { # Replace with the actual ARN of the KMS key used by the S3 bucket arn = "arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab" enable_key_rotation = true }
