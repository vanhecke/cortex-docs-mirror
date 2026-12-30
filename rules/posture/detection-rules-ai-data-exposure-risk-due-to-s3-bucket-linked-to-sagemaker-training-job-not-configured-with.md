# AI data exposure risk due to S3 bucket linked to SageMaker training job not configured with secure data transport policy

ID: posture/detection-rules-ai-data-exposure-risk-due-to-s3-bucket-linked-to-sagemaker-training-job-not-configured-with
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AI training data exposure is a significant risk when AWS S3 buckets linked to SageMaker jobs lack secure data transport policies. Attackers could exploit this attack path by intercepting data transmitted over HTTP. Data breaches can occur if sensitive AI training data is transmitted insecurely over HTTP. Compromised data may lead to intellectual property theft, model poisoning, and reputational damage. Unencrypted communication exposes data to eavesdropping and manipulation. Mitigate this risk by configuring secure data transport policy that ensures REST API access to your S3 bucket occurs over HTTPS, rejecting any requests made over HTTP. This ensures all data transfer occurs over a secure channel, protecting against unauthorized access and data breaches. Enforcing HTTPS is a fundamental security best practice for data in transit. Immediately configure the S3 bucket to require HTTPS for all communication. Implement and regularly review access controls to further minimize the risk of unauthorized access. Proactive security measures protect sensitive AI training data and maintain data integrity.

## Response

[MISCONFIGURATION] Sign into the AWS console Navigate to Amazon S3 Dashboard Click on 'Buckets' (Left Panel) Choose the reported S3 bucket On 'Permissions' tab, Click on 'Bucket Policy' Add a bucket policy that explicitly denies (Effect: Deny) all access (Action: s3:) from anybody who browses (Principal: ) to Amazon S3 objects within an Amazon S3 bucket if they are not accessed through HTTPS (aws:SecureTransport: false). Below is the sample policy: { 'Sid': 'ForceSSLOnlyAccess', 'Effect': 'Deny', 'Principal': '*', 'Action': 's3:GetObject', 'Resource': 'arn:aws:s3:::bucket_name/*', 'Condition': { 'Bool': { 'aws:SecureTransport': 'false' } } }
