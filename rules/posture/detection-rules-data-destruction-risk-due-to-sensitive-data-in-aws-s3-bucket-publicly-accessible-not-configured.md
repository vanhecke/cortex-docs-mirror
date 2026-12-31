# Data destruction risk due to sensitive data in AWS S3 bucket publicly accessible not configured with MFA delete
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001242
FType: Data destruction risk due to sensitive data in AWS S3 bucket publicly accessible not configured with MFA delete
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-destruction-risk-due-to-sensitive-data-in-aws-s3-bucket-publicly-accessible-not-configured

## Description

Publicly accessible AWS S3 buckets without MFA delete enabled pose a significant data destruction risk if they contain sensitive information. Unauthorized actors could potentially delete data without authorization, leading to data loss and business disruption. Attackers might exploit publicly accessible S3 buckets to gain unauthorized access. They could then delete sensitive data, causing irreversible data loss and potentially impacting compliance and legal obligations. This risk is amplified by the absence of MFA delete, which would allow unauthorized deletion without additional authentication. Mitigate this risk by immediately enforcing stricter access controls on the S3 bucket. Restrict access to only authorized users and groups using appropriate IAM policies. Enable 's3:DeleteObject' permission only for authorized users requiring this capability. Additionally, enable MFA delete on the bucket to add an extra layer of protection against unauthorized deletions. To prevent future occurrences, implement a robust security configuration management process. Regularly review and audit S3 bucket permissions, ensuring only necessary permissions are granted. Enforce the principle of least privilege and always enable MFA delete for buckets containing sensitive data.

## Remediation

[PUBLIC_ACCESS] Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under 'Access Control List', Click on 'Authenticated users group' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to PUT/CREATE/REPLICATE/DELETE objects in your S3 bucket. You may also want to specifically limit the 'Principal' ability to perform specific PUT/CREATE/REPLICATE/DELETE functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Make sure updating 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access. [MISCONFIGURATION] Using console you can enable versioning on the bucket but you cannot enable MFA delete. You can do it via only with the AWS CLI: aws s3api put-bucket-versioning --bucket <BUCKET_NAME> --versioning-configuration Status=Enabled,MFADelete=Enabled --mfa '<MFA_SERIAL_NUMBER> <MFA_CODE>' NOTE: The bucket owner, the AWS account that created the bucket (root account), and all authorized IAM users can enable versioning, but only the bucket owner (root account) can enable MFA Delete. Successful execution will enable the S3 bucket versioning and MFA delete on the bucket. [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly place
