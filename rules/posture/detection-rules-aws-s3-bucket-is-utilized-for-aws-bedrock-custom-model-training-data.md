# AWS S3 bucket is utilized for AWS Bedrock Custom model training data
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001435
FType: AWS S3 bucket is utilized for AWS Bedrock Custom model training data
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-is-utilized-for-aws-bedrock-custom-model-training-data

## Description

AWS S3 buckets storing AWS Bedrock custom model training data improperly configured could risk unauthorized access and data breaches. These buckets contain sensitive training datasets crucial for Bedrock's functionality. Misconfiguration, such as public accessibility or overly permissive 'GetObject' permissions, exposes this data to unauthorized users or malicious actors. Compromise could lead to data exfiltration, model theft, intellectual property loss, and reputational damage. Data breaches from this misconfiguration result in significant financial losses, regulatory fines, and legal liabilities. Implementing robust security practices is critical to maintaining data integrity and confidentiality, protecting intellectual property, and ensuring compliance. Mitigate risks by enforcing least privilege access, restricting bucket policies to only authorized users and IP addresses, enabling encryption (SSE-S3 or KMS), and regularly auditing access logs. Employ strong access control lists (ACLs) and consider using AWS Identity and Access Management (IAM) roles for granular permission management. Restrict access to trusted IP addresses and monitor for suspicious activity.

## Remediation

Manual steps: S3 Bucket - This finding identifies an AWS S3 bucket used to store training data for AWS Bedrock Custom models. While the finding itself doesn't indicate a misconfiguration, it highlights the importance of securing these buckets to prevent unauthorized access and data breaches. Improperly configured S3 buckets can lead to sensitive information being exposed, potentially impacting the integrity and confidentiality of your training data: To enhance the security of the S3 bucket used for AWS Bedrock Custom model training data, follow these steps: Implement Strict Access Controls: Use AWS Identity and Access Management (IAM) to define granular permissions for users and roles accessing the S3 bucket. Grant only the necessary permissions for each user or role to interact with the bucket. Consider using AWS Organizations to enforce consistent security policies across your AWS environment. Enable Encryption: Configure server-side encryption for the S3 bucket using either AWS KMS (Key Management Service) or S3 managed keys. This ensures that data is encrypted at rest, protecting it from unauthorized access even if the bucket is compromised. Audit Permissions: Regularly review and audit the permissions granted to users and roles accessing the S3 bucket. Identify and revoke any unnecessary or outdated permissions. Utilize AWS CloudTrail to track and audit all API calls made to the S3 bucket, providing visibility into access patterns and potential security threats. Note: Carefully review and test these steps before implementing them in your production environment. Incorrect configuration can impact the functionality of your AWS Bedrock Custom model training jobs. Refer to the AWS documentation for detailed guidance on configuring S3 bucket security: https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html
