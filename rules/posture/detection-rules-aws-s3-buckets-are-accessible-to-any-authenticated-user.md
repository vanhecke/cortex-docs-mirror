# AWS S3 buckets are accessible to any authenticated user
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000032
FType: AWS S3 buckets are accessible to any authenticated user
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-buckets-are-accessible-to-any-authenticated-user

## Description

AWS S3 buckets configured with overly permissive access controls allow any authenticated user to access sensitive data. This misconfiguration exposes data to unauthorized internal users or compromised credentials. AWS S3 buckets offer various access control mechanisms, including bucket policies and access control lists (ACLs). Incorrectly configuring these settings, allowing access to 'authenticated users', bypasses intended restrictions. Attackers with legitimate AWS credentials, even those with limited privileges, could access sensitive data stored in the bucket, leading to data breaches and potential regulatory violations. Data breaches resulting from this misconfiguration can cause significant financial losses, reputational damage, and legal repercussions. Implementing least privilege access control ensures only authorized users and services can access specific S3 buckets and their contents, thereby minimizing the impact of compromised credentials. To mitigate this risk, restrict bucket access to specific IAM users, roles, or groups using granular policies. Implement strong access control lists, limiting access only to trusted IPs and services. Regularly review and audit bucket policies and ACLs to ensure appropriate access controls are maintained and updated as needed.

## Remediation

Manual steps: S3 Bucket - This finding indicates that an AWS S3 bucket is configured to allow access to any authenticated AWS user. This means that anyone with valid AWS credentials can access the contents of the bucket, potentially exposing sensitive data. This significant security risk should be addressed immediately: Login to the AWS Console: Access the AWS Management Console using your AWS account credentials. Navigate to the 'S3' service: In the AWS console, search for and select the 'S3' service. Click on the 'S3' resource reported in the alert: Locate the specific S3 bucket identified in the alert and click on it. Click on the 'Permissions' tab: Within the S3 bucket details, select the 'Permissions' tab. Under 'Public access', Under 'Access control list (ACL)', choose 'Edit'. To undo permissions for anyone with an AWS account, beside 'Authenticated Users group (anyone with an AWS account)', remove the selection from the following ACL permissions: Objects - List, Bucket ACL - Read. Click on Save: After making the necessary changes, click on the 'Save changes' button to apply the new permissions settings. Note: Carefully review the changes before saving them. Unchecking these options may impact the functionality of your application if it relies on public access to the S3 bucket. It is recommended to test the changes thoroughly in a non-production environment before implementing them in production. CLI code: S3 Bucket - This command sets the access control list (ACL) of the S3 bucket to private, restricting access to only the bucket owner. This prevents any authenticated AWS users from accessing the bucket's contents: aws s3api put-bucket-acl --bucket ${entity} --acl private --region ${entity} Terraform code: S3 Bucket - This code will modify the ACL of the S3 bucket to restrict access to only the bucket owner: resource "aws_s3_bucket_acl" "restrict_bucket_access" { bucket = aws_s3_bucket.example.id acl = "private" }
