# AI model tampering risk due to publicly writable S3 bucket used for storing SageMaker training job output
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001392
FType: AI model tampering risk due to publicly writable S3 bucket used for storing SageMaker training job output
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-tampering-risk-due-to-publicly-writable-s3-bucket-used-for-storing-sagemaker-training

## Description

Publicly writable AWS S3 buckets storing SageMaker training job output pose a significant risk of AI model tampering, leading to compromised model integrity and accuracy. Attackers could exploit this attack path by writing malicious data into the S3 bucket, potentially altering the training data or replacing the trained model with a compromised version. This could result in inaccurate predictions, biased outputs, or even malicious behavior from the AI model. Mitigate this risk by immediately restricting write access to the S3 bucket. Implement granular access control lists (ACLs) or bucket policies that only allow authorized users and services to write data. This ensures only legitimate processes can modify training data and model artifacts. To prevent future occurrences, enforce least privilege principles when configuring S3 buckets. Regularly review and audit bucket permissions, and consider using encryption at rest and in transit for added protection. Adopt a strong access control policy for all S3 buckets.

## Remediation

[PUBLIC_ACCESS] Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under 'Access Control List', Click on 'Authenticated users group' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to PUT/CREATE/REPLICATE/DELETE objects in your S3 bucket. You may also want to specifically limit the 'Principal' ability to perform specific PUT/CREATE/REPLICATE/DELETE functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Make sure updating 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access.
