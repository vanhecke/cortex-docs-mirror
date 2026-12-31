# AI data exposure risk due to publicly readable S3 bucket used for SageMaker training jobs
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001393
FType: AI data exposure risk due to publicly readable S3 bucket used for SageMaker training jobs
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-data-exposure-risk-due-to-publicly-readable-s3-bucket-used-for-sagemaker-training-jobs

## Description

Publicly accessible S3 buckets used for SageMaker training data pose a significant risk of sensitive AI data exposure. Malicious actors could access and potentially misuse training datasets, compromising model integrity and violating data privacy regulations. Attackers could exploit misconfigured S3 bucket permissions, gaining unauthorized read access to sensitive data used to train machine learning models. This exposes the organization to data breaches, reputational damage, and potential legal repercussions. Compromised training data could also lead to biased or manipulated models. Mitigate this risk by implementing least privilege access controls on all S3 buckets. Restrict access to only authorized users and services using IAM roles and policies. Regularly audit bucket permissions to ensure they align with security best practices. Employ encryption at rest and in transit to further protect sensitive data. Immediately revoke public read permissions on all S3 buckets containing SageMaker training data. Implement robust access control lists (ACLs) and bucket policies, granting only necessary permissions. Regularly review and update these policies to maintain a strong security posture.

## Remediation

[PUBLIC_ACCESS] Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under ''Access Control List'', Click on ''Authenticated users group'' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to GET/LIST objects in your S3 bucket. You may also want to specifically limit the 'Principal' ability to perform specific GET/LIST functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Make sure updating 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access.
