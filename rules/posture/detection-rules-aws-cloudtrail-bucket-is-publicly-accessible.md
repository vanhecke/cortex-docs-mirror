# AWS CloudTrail bucket is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000001
FType: AWS CloudTrail bucket is publicly accessible
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-bucket-is-publicly-accessible

## Description

Publicly accessible Amazon S3 buckets storing AWS CloudTrail data pose a significant security risk, enabling unauthorized access to sensitive audit logs. This exposes crucial information about account activity, potentially leading to data breaches and compromised security posture. CloudTrail logs contain detailed records of API calls made within the AWS account. Storing these logs in a publicly accessible S3 bucket allows anyone to download and analyze this data, revealing sensitive information such as user activity, infrastructure configurations, and security events. Attackers could exploit this to gain unauthorized access or identify further vulnerabilities within the environment. The impact of this misconfiguration is severe, resulting in data breaches, regulatory non-compliance, and reputational damage. Maintaining the confidentiality and integrity of CloudTrail data is crucial for effective security monitoring and incident response. Best practices mandate strict access control to protect sensitive audit data. To mitigate this risk, ensure that S3 buckets storing CloudTrail data are configured with appropriate access control lists (ACLs) and bucket policies. Restrict access to only authorized users and applications using IAM roles and policies. Regularly review and update access controls to prevent unauthorized access. Utilize CloudTrail's integration with other AWS services, like Amazon S3, for secure log storage and management.

## Remediation

Manual steps: S3 Bucket - This remediation address the S3 bucket storing CloudTrail data that is publicly accessible. This poses a significant security risk as sensitive audit data could be accessed by unauthorized individuals or applications: Access the S3 Bucket: Log in to the AWS Console and navigate to the 'S3' service. Locate the S3 bucket identified in the alert. Review Permissions: Within the S3 bucket, click on the 'Permissions' tab. Access Control List (ACL): If the 'Access Control List' is set to 'Public', follow these steps: Click on 'Everyone' under 'Access Control List'. Uncheck all items under 'Everyone'. Click on 'Save'. Bucket Policy: If the 'Bucket Policy' is set to public, follow these steps: Under 'Bucket Policy', modify the policy to revoke public access. Ensure that the policy only grants access to authorized users or applications. Click on 'Save'. If the 'Bucket Policy' is not required, delete the existing 'Bucket Policy'. Note: Carefully review and test the changes made to the S3 bucket's permissions before implementing them. Ensure that the modifications do not disrupt the intended access to CloudTrail data by authorized users or applications. CLI code: S3 Bucket - This command sets the public access block configuration for the S3 bucket identified in the finding. It disables public access to the bucket by setting all public access block configuration options to true: aws s3api put-public-access-block --bucket ${entity} --public-access-block-configuration '{"BlockPublicAcls":true,"IgnorePublicAcls":true,"BlockPublicPolicy":true,"RestrictPublicBuckets":true}' --region ${entity} Terraform code: S3 Bucket - This Terraform code remediates the policy violation by configuring the CloudTrail bucket to be private. It creates a new S3 bucket for CloudTrail logs, configures bucket logging for the new bucket, and updates the CloudTrail trail to use the new bucket. This ensures that CloudTrail logs are stored in a private S3 bucket, protecting sensitive audit data: # Configure the CloudTrail bucket to be private resource "aws_s3_bucket_public_access_block" "example" { bucket = aws_s3_bucket.example.id block_public_acls = true block_public_policy = true ignore_public_acls = true restrict_public_buckets = true }
