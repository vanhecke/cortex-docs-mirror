# AWS S3 bucket used for storing AWS Sagemaker training job output

ID: posture/detection-rules-aws-s3-bucket-used-for-storing-aws-sagemaker-training-job-output
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Improperly configured AWS S3 buckets storing Sagemaker training job output expose sensitive model data to unauthorized access. Sagemaker utilizes S3 buckets to store training outputs, including model artifacts and results. Inadequate access controls could allow unauthorized entities to download, modify, or delete this sensitive data. Untrusted IP addresses accessing these buckets directly increase the risk of data breaches and intellectual property theft. Compromised training outputs could lead to model manipulation, resulting in inaccurate predictions or malicious use of the trained model. This exposes the organization to significant financial losses and reputational damage. Maintaining strict access control minimizes this risk. Implement least privilege access; only grant necessary permissions to authorized users and services. Enable encryption at rest and in transit for all data stored in the S3 bucket. Regularly audit access logs and implement robust monitoring for suspicious activity originating from untrusted IP addresses.

## Response

To protect the S3 buckets utilized by the Sagemaker training job, please refer to the following link for recommended best practices https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html
