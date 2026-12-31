# AWS S3 bucket has global view ACL permissions enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000172
FType: AWS S3 bucket has global view ACL permissions enabled
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-has-global-view-acl-permissions-enabled

## Description

Unrestricted access to AWS S3 bucket object permissions via globally enabled ACLs allows unauthorized entities to view sensitive metadata, potentially leading to data breaches or further exploitation. This misconfiguration exposes sensitive information about bucket contents and settings, enabling attackers to plan more sophisticated attacks. The AWS S3 bucket's Access Control List (ACL) settings manage access to objects within the bucket. Globally enabling 'All Users' view permissions grants read access to object metadata to anyone, regardless of their identity. This exposes sensitive information and allows attackers to enumerate objects, identify potential targets for further attacks, or gain reconnaissance on the organization's data. The impact of this misconfiguration ranges from unauthorized data exposure to potential data breaches and regulatory non-compliance. Restricting access to only authorized users and entities is crucial for maintaining data confidentiality and integrity. Properly configured ACLs ensure only authenticated users with appropriate permissions can view bucket contents. To mitigate this risk, disable global view ACL permissions for 'All Users' on all S3 buckets. Implement a principle of least privilege, granting only necessary access to specific users or groups. Regularly review and audit bucket permissions to identify and remediate any unintended access grants. Utilize AWS Identity and Access Management (IAM) roles and policies for granular control over access.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Go to the AWS console S3 dashboard. Select your bucket by clicking on the bucket name. Select the Permissions tab and 'Access Control List.' Under 'Everyone (public access)', uncheck 'Read' bucket permission Click on 'Save changes'
