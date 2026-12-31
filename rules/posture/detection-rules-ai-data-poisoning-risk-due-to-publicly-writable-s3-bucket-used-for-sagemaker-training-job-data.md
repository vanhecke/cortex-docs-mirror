# AI data poisoning risk due to publicly writable S3 Bucket used for SageMaker training job data
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001389
FType: AI data poisoning risk due to publicly writable S3 Bucket used for SageMaker training job data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-data-poisoning-risk-due-to-publicly-writable-s3-bucket-used-for-sagemaker-training-job-data

## Description

Publicly writable AWS S3 buckets storing SageMaker training data pose a significant risk of AI data poisoning, compromising model integrity and potentially leading to inaccurate or malicious outputs. Attackers could exploit this attack path by modifying training datasets within publicly accessible S3 buckets. This manipulation could introduce biases, inject malicious data points, or corrupt the data, resulting in compromised model accuracy and potentially harmful predictions. The risk is amplified by the sensitive nature of AI training data, often containing proprietary information or personally identifiable data. Mitigate this risk by immediately restricting access to S3 buckets used for SageMaker training. Implement fine-grained access controls, allowing only authorized users and services to write data. Regularly audit bucket permissions to ensure continued compliance with least privilege principles. Avoid this risk by enforcing the principle of least privilege. Restrict S3 bucket permissions to only allow access from approved SageMaker instances and users. Implement automated monitoring and alerting for unauthorized access attempts or changes to bucket permissions.

## Remediation

[PUBLIC_ACCESS] Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under 'Access Control List', Click on 'Authenticated users group' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to PUT/CREATE/REPLICATE/DELETE objects in your S3 bucket. You may also want to specifically limit the 'Principal' ability to perform specific PUT/CREATE/REPLICATE/DELETE functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Make sure updating 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access.
