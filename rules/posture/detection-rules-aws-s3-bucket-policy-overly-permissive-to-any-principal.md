# AWS S3 bucket policy overly permissive to any principal
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000576
FType: AWS S3 bucket policy overly permissive to any principal
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-policy-overly-permissive-to-any-principal

## Description

Overly permissive AWS S3 bucket policies allow unauthorized access to sensitive data. This misconfiguration exposes data to any principal, bypassing intended access controls. AWS S3 buckets store data; a policy granting AWS 'full access' or '*' allows any user or service to read, write, and delete objects. Untrusted actors could exploit this to exfiltrate sensitive data, modify or delete files, or even perform ransomware attacks. The impact of this misconfiguration includes data breaches, regulatory non-compliance, and reputational damage. Restricting access to only authorized users and services using the principle of least privilege minimizes the impact of a compromised account. Strong access control is crucial for data protection. Implement least privilege by granting only necessary permissions to specific users and services. Regularly review and update bucket policies, ensuring that only authorized entities have access. Enable Block Public Access settings to prevent unintended public exposure. Use fine-grained access control mechanisms like IAM roles and policies to further enhance security.

## Remediation

Log in to the AWS console Navigate to the S3 dashboard Choose the reported S3 bucket In the 'Permissions' tab, click on the 'Bucket Policy' Update the S3 bucket policy, by removing Principal conatining wildcard() to specific accounts, Services or IAM entities. Also restrict S3 action operations to specific instead of using wildcard (). In the 'Permissions' tab, click on the 'Block public access' and enable 'Block public and cross-account access to buckets and objects through any public bucket or access point policies'
