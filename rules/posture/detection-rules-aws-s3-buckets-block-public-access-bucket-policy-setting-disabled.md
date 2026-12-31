# AWS S3 Buckets Block public access bucket policy setting disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001520
FType: AWS S3 Buckets Block public access bucket policy setting disabled
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-buckets-block-public-access-bucket-policy-setting-disabled

## Description

AWS S3 buckets with the 'Block public access' setting disabled or "Block public access to buckets and objects granted through new public bucket or access point policies" setting or "Block public and cross-account access to buckets and objects through any public bucket or access point policies" disabled pose a significant security risk, allowing unauthorized access to sensitive data. The 'Block public access' setting in Amazon S3 controls public accessibility of buckets and objects. Disabling this setting, either intentionally or through misconfiguration, exposes data to the internet, potentially leading to data breaches, unauthorized modification, or ransomware attacks by malicious actors or accidental exposure. The impact of this misconfiguration can range from data loss and regulatory non-compliance to reputational damage and financial losses. Enabling this setting ensures only authorized users can access the data, minimizing the risk of data breaches and improving overall security posture. To mitigate this risk, enable the 'Block all public access' setting for all S3 buckets. Alternatively, use "Block public access to buckets and objects granted through new public bucket or access point policies" and "Block public and cross-account access to buckets and objects through any public bucket or access point policies", depending on your specific requirements. Regularly review and audit S3 bucket configurations to prevent accidental or malicious changes.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Login to the AWS Console Navigate to the 'S3' service Click on the 'S3' resource reported in the alert Click on the 'Permissions' Under 'Block public access (bucket settings)' click on 'Edit' Select 'Block all public access' checkbox or the below settings according to your organisation requirements "Block public access to buckets and objects granted through new public bucket or access point policies" "Block public and cross-account access to buckets and objects through any public bucket or access point policies" Click on 'Save Changes' 'Confirm' the changes Note: Make sure updating 'Block public access' setting does not affect S3 bucket data access.
