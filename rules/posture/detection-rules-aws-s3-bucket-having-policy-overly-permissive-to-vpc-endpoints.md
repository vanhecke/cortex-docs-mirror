# AWS S3 bucket having policy overly permissive to VPC endpoints

ID: posture/detection-rules-aws-s3-bucket-having-policy-overly-permissive-to-vpc-endpoints
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Overly permissive AWS S3 bucket policies allowing access from VPC endpoints create a significant security risk. AWS S3 buckets configured with overly permissive policies granting excessive access to VPC endpoints expose sensitive data. Untrusted IP addresses or compromised VPC endpoints could exploit this misconfiguration, gaining unauthorized access to the bucket's contents. This could lead to data breaches, exfiltration, or modification of sensitive information. The impact of this misconfiguration is potentially severe, ranging from data loss and regulatory non-compliance to significant financial and reputational damage. Following the principle of least privilege ensures that only necessary permissions are granted, minimizing the potential impact of a compromise. Restricting access reduces the attack surface and limits the scope of any potential breach. Mitigate this risk by implementing granular access control using AWS Identity and Access Management (IAM). Review and refine S3 bucket policies, granting only the minimum necessary permissions to VPC endpoints. Regularly audit S3 bucket configurations and policies to identify and remediate any overly permissive settings.

## Response

Manual steps: S3 Bucket - Manual remediation steps: Log in to the AWS console Navigate to the S3 dashboard Choose the reported S3 bucket In the 'Permissions' tab, click on the 'Bucket Policy' Update the S3 bucket policy for the VPC endpoint so that it has only required permissions instead of full S3 permission. Refer for example: https://docs.aws.amazon.com/AmazonS3/latest/dev/example-bucket-policies-vpc-endpoint.html
