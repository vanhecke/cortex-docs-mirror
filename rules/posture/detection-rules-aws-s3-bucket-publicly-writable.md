# AWS S3 bucket publicly writable
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000523
FType: AWS S3 bucket publicly writable
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-publicly-writable

## Description

Publicly writable AWS S3 buckets allow unauthorized access to sensitive data stored within. This misconfiguration exposes data to malicious actors and data breaches. The S3 service relies on Access Control Lists (ACLs) and bucket policies to manage access. Incorrectly configured ACLs or bucket policies that grant 'Put', 'Create', 'Update', 'Replicate', 'Write', or 'Delete' permissions to the world, allow anyone to modify or delete bucket contents. This exposes data to unauthorized access, modification, or deletion. A successful attack could lead to data exfiltration, modification, or deletion, resulting in significant financial, legal, and reputational damage. Best practices dictate strict control over S3 bucket permissions to prevent unauthorized access. Data loss and compliance violations are possible consequences. Implement least privilege access controls. Restrict access to only trusted users and services via appropriately configured ACLs and bucket policies. Regularly review and audit S3 bucket permissions to identify and rectify any misconfigurations. Use strong encryption to protect data at rest and in transit. Employ multi-factor authentication (MFA) for enhanced security. Note: This rule excludes AWS S3 buckets that are configured to host public static websites.

## Remediation

Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under 'Access Control List', Click on 'Authenticated users group' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to PUT/CREATE/REPLICATE/DELETE objects in your S3 bucket. You may also want to specifically limit the 'Principal' ability to perform specific PUT/CREATE/REPLICATE/DELETE functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Make sure updating 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access.
