# Data breach risk due to sensitive data in AWS S3 bucket that is publicly writable
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001238
FType: Data breach risk due to sensitive data in AWS S3 bucket that is publicly writable
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-breach-risk-due-to-sensitive-data-in-aws-s3-bucket-that-is-publicly-writable

## Description

Sensitive data stored in publicly writable AWS S3 buckets poses a significant data breach risk. Attackers could exploit this attack path to access, modify, or delete sensitive information. Attackers can leverage the public write permissions to directly upload malicious data or overwrite existing sensitive files. This compromises data confidentiality, integrity, and availability, leading to potential regulatory fines and reputational damage. Mitigate this risk by immediately restricting access to the S3 bucket. Implement appropriate access control lists (ACLs) and bucket policies to allow only authorized users and applications to write data. Regularly review and audit bucket permissions to ensure they align with least privilege principles. To prevent future occurrences, enforce a strict "least privilege" principle for all S3 buckets. Regularly scan for publicly accessible buckets and remediate any misconfigurations. Implement automated security monitoring and alerting to detect and respond promptly to unauthorized access attempts.

## Remediation

[PUBLIC_ACCESS] Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under 'Access Control List', Click on 'Authenticated users group' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to PUT/CREATE/REPLICATE/DELETE objects in your S3 bucket. You may also want to specifically limit the 'Principal' ability to perform specific PUT/CREATE/REPLICATE/DELETE functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Make sure updating 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access. [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly place
