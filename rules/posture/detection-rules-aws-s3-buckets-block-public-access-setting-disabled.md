# AWS S3 Buckets Block public access setting disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000430
FType: AWS S3 Buckets Block public access setting disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-buckets-block-public-access-setting-disabled

## Description

AWS S3 buckets with the 'Block public access' setting disabled pose a significant security risk, allowing unauthorized access to sensitive data. The 'Block public access' setting in AWS S3 controls public accessibility of bucket resources. Disabling this setting exposes the bucket's contents to the internet, potentially leading to data breaches, unauthorized modifications, or ransomware attacks from untrusted IPs. Attackers could exploit this misconfiguration to exfiltrate sensitive data or disrupt operations. Data breaches resulting from this misconfiguration can lead to regulatory fines, reputational damage, and loss of customer trust. Enabling 'Block public access' is crucial for maintaining data confidentiality and integrity. It prevents accidental or malicious public exposure, minimizing the risk of unauthorized access and data breaches. To mitigate this risk, ensure the 'Block public access' setting is enabled for all S3 buckets. Regularly review bucket configurations and implement automated checks to detect and remediate any instances where this setting is disabled. Employ strong access control lists (ACLs) and IAM policies to further restrict access to S3 resources.

## Remediation

Login to the AWS Console Navigate to the 'S3' service Click on the 'S3' resource reported in the alert Click on the 'Permissions' Under 'Block public access' click on 'Edit' Select 'Block all public access' checkbox Click on Save 'Confirm' the changes Note: Make sure updating 'Block public access' setting does not affect S3 bucket data access.
