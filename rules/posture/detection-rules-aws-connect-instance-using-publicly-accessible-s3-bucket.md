# AWS Connect instance using publicly accessible S3 bucket
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001510
FType: AWS connect instance using publicly accessible S3 bucket
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-connect-instance-using-publicly-accessible-s3-bucket

## Description

Publicly accessible storage buckets used by Connect instances to store chat transcripts, call recordings, and screen recordings pose a critical misconfiguration, leading to exposure of sensitive operational data. AWS Connect instances leverage storage buckets for critical operational data, including 'CHAT_TRANSCRIPTS', 'CALL_RECORDINGS', and 'SCREEN_RECORDINGS'. When these buckets are publicly accessible, an attacker can directly access and exfiltrate highly confidential customer interactions and internal business information without requiring authentication, leading to data breaches. This misconfiguration bypasses intended access controls, making sensitive data immediately available to unauthorized parties. The impact of such a misconfiguration includes severe reputational damage, regulatory penalties for data breaches, and potential financial losses due to compromised customer trust and competitive intelligence exposure. Ensuring these storage buckets are not publicly accessible is a fundamental security practice to safeguard sensitive communications and proprietary operational details, maintaining data confidentiality and integrity. To mitigate this misconfiguration, implement strict access controls on storage buckets. Review bucket policies and access control lists (ACLs) to remove any public read permissions. Configure buckets to block public access at the account or bucket level. Ensure that access is restricted to authorized service principals or roles, following the principle of least privilege, and enable logging to monitor access attempts.

## Remediation

To update the publicly accessible setting of a bucket, perform the following actions: Log in to the AWS Console Navigate to the 'S3' service Click on the S3 resource reported in the alert Click on the 'Permissions' tab If Access Control List is set to 'Public' follow the below steps Under 'Access Control List', Click on 'Everyone' and uncheck all items Under 'Access Control List', Click on 'Authenticated users group' and uncheck all items Click on Save changes If 'Bucket Policy' is set to public follow the below steps Under 'Bucket Policy', Select 'Edit Bucket Policy' and consider defining what explicit 'Principal' should have the ability to GET/LIST objects in your S3 bucket. You may also want to limit the 'Principal' ability to perform specific GET/LIST functions, without the wild card. If 'Bucket Policy' is not required delete the existing 'Bucket Policy'. Click on Save changes Note: Ensure updating the 'Access Control List' or 'Bucket Policy' does not affect S3 bucket data access.
