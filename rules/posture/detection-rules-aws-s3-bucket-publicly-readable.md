# AWS S3 bucket publicly readable
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000524
FType: AWS S3 bucket publicly readable
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-publicly-readable

## Description

Publicly readable AWS S3 buckets allow unauthorized access to sensitive data. This misconfiguration exposes data to anyone with knowledge of the bucket name, potentially leading to data breaches and reputational damage. The S3 service lacks inherent namespace protection; improperly configured Access Control Lists (ACLs) and bucket policies enable unintended read access. Attackers can exploit this to download or list bucket contents, compromising sensitive information. Failure to implement appropriate security measures increases the risk of data exfiltration. A data breach resulting from this misconfiguration could expose confidential customer data, intellectual property, or other sensitive information. Implementing strong access controls is critical to protecting data confidentiality and integrity. Maintaining a secure configuration reduces the likelihood of a successful attack. To mitigate this risk, enforce least privilege by restricting access to only authorized users and services. Regularly review and update bucket policies and ACLs to ensure they align with security best practices. Implement robust monitoring and alerting to detect unauthorized access attempts. Consider using server-side encryption to further protect data at rest.

## Remediation

Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under ''Access Control List'', Click on ''Authenticated users group'' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to GET/LIST objects in your S3 bucket. You may also want to specifically limit the 'Principal' ability to perform specific GET/LIST functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Make sure updating 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access.
