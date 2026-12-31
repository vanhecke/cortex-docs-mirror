# AWS S3 Buckets Block public access ACL setting disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001519
FType: AWS S3 Buckets Block public access ACL setting disabled
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-buckets-block-public-access-acl-setting-disabled

## Description

AWS S3 buckets lacking enabled 'Block public access' settings, including "Block public access to buckets and objects granted through new public bucket or access point policies" or "Block public and cross-account access to buckets and objects through any public bucket or access point policies", expose sensitive data to unauthorized access, creating a significant security risk. The 'Block public access' configuration controls the public accessibility of storage buckets and their objects. Disabling this crucial setting, whether intentionally or due to misconfiguration, directly exposes data to the internet. This misconfiguration can enable malicious actors to initiate data breaches, unauthorized data modification, or even deploy ransomware attacks, compromising data integrity and confidentiality. The impact of this misconfiguration is severe, ranging from extensive data loss and regulatory non-compliance to significant reputational damage and financial penalties. Enabling the 'Block public access' setting is critical as it acts as a safeguard, ensuring only authorized entities can access the data. This minimizes the likelihood of data breaches and substantially strengthens the overall security posture. To mitigate this risk, enable the 'Block all public access' setting for all storage buckets. Alternatively, configure "Block public access to buckets and objects granted through new public bucket or access point policies" and "Block public and cross-account access to buckets and objects through any public bucket or access point policies" based on specific access requirements. Consistent review and auditing of bucket configurations are essential to prevent both accidental misconfigurations and malicious alterations.

## Remediation

Manual steps: S3 Bucket - Manual remediation steps: Login to the AWS Console Navigate to the 'S3' service Click on the 'S3' resource reported in the alert Click on the 'Permissions' Under 'Block public access (bucket settings)' click on 'Edit' Select 'Block all public access' checkbox or the below settings according to your organisation requirements 'Block public access to buckets and objects granted through new access control lists (ACLs)' 'Block public access to buckets and objects granted through any access control lists (ACLs)' Click on 'Save Changes' 'Confirm' the changes Note: Make sure updating 'Block public access' setting does not affect S3 bucket data access.
