# AWS S3 bucket with cross-account access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000989
FType: AWS S3 bucket with cross-account access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-with-cross-account-access

## Description

AWS S3 buckets granting cross-account access to sensitive actions represent a significant security risk. These permissions allow external AWS accounts to modify bucket policies, access control lists, encryption settings, and potentially delete data. The misconfiguration involves allowing principals from other AWS accounts to execute actions such as 's3:DeleteBucketPolicy', 's3:PutBucketAcl', 's3:PutBucketPolicy', 's3:PutEncryptionConfiguration', and 's3:PutObjectAcl' on an S3 bucket. This broad access enables attackers to gain control of the bucket, exfiltrating data, modifying configurations, or even deleting the entire bucket's contents. Such a misconfiguration can lead to data breaches, unauthorized modifications, and service disruption. Restricting cross-account access is crucial for maintaining data integrity, confidentiality, and availability. Implementing least privilege ensures that only necessary access is granted, minimizing the impact of potential breaches. To mitigate this, restrict cross-account access by removing or modifying S3 bucket policies. Only grant necessary permissions to specific AWS accounts and users, using least privilege principles.

## Remediation

Login to the AWS Console Navigate to the 'S3' service Click on the 'S3' resource reported in the alert Choose Permissions, and then choose Bucket Policy. In the Bucket policy editor text box, do one of the following: 5a. Remove the statements that grant access to denied actions to other AWS accounts or 5b. Remove the permitted denied actions from the statements Choose Save.
