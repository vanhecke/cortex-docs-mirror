# AWS S3 bucket access control lists (ACLs) in use
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000691
FType: AWS S3 bucket access control lists (ACLs) in use
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-access-control-lists-acls-in-use

## Description

AWS S3 buckets employing Access Control Lists (ACLs) present a significant security risk. ACLs are outdated and less secure compared to modern access control mechanisms. S3 buckets utilize ACLs for managing access, granting permissions at the bucket level. Relying solely on ACLs leaves the buckets vulnerable to misconfigurations and potential data breaches. Attackers can exploit improperly configured ACLs to gain unauthorized access, leading to data exfiltration or modification. Failure to enforce the best practice of using IAM policies or bucket policies instead of ACLs may result in sensitive data exposure and compromise of the entire S3 bucket. This misconfiguration violates the principle of least privilege and increases the attack surface. To mitigate this risk, replace ACLs with IAM policies or bucket policies. IAM policies offer granular control over user access, while bucket policies allow defining fine-grained access rules at the bucket level. Regularly review and update these policies to maintain a strong security posture.

## Remediation

Login to the AWS Console Navigate to the 'S3' service Click on the 'S3' resource reported in the alert Click on the 'Permissions' tab Under 'Object Ownership' click 'Edit' Select 'ACLs disabled (recommended)' Click on 'Save changes'
