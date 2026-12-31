# AWS S3 Bucket Policy allows public access to CloudTrail logs
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000221
FType: AWS S3 Bucket Policy allows public access to CloudTrail logs
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-policy-allows-public-access-to-cloudtrail-logs

## Description

Publicly accessible Amazon S3 buckets storing CloudTrail logs pose a significant security risk. CloudTrail logs contain detailed information about all API calls within an AWS account, making them a valuable target for attackers. CloudTrail logs are typically stored in designated S3 buckets. A misconfiguration allowing public access to these buckets exposes sensitive operational data, including API keys, user credentials, and infrastructure details. Attackers could exploit this to gain unauthorized access, escalate privileges, or perform reconnaissance for further attacks. The impact of this misconfiguration could be extensive, ranging from data breaches and account compromise to complete loss of control over the AWS environment. Maintaining strict control over CloudTrail logs is crucial for maintaining the integrity and confidentiality of the AWS account and its associated resources. Preventing unauthorized access is paramount for incident response and security auditing. To mitigate this risk, ensure S3 buckets storing CloudTrail logs have restrictive bucket policies and ACLs that deny public access. Regularly review and audit bucket policies to identify and remediate any misconfigurations. Implement strong access control measures and employ least privilege principles to limit access to only authorized personnel and systems.

## Remediation

Sign in to the AWS Console Goto S3 Choose the reported S3 bucket and click Properties In the Properties pane, click the Permissions tab. If the Edit bucket policy button is present, select it. Remove any statement having an effect Set to 'Allow' and a principal set to '*'. Note: We recommend that you do not configure CloudTrail to write into an S3 bucket that resides in a different AWS account.
