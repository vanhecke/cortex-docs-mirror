# AWS S3 bucket not configured with secure data transport policy
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000229
FType: AWS S3 bucket not configured with secure data transport policy
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-bucket-not-configured-with-secure-data-transport-policy

## Description

AWS S3 buckets lacking secure data transport are susceptible to data breaches during transit. AWS S3 buckets should enforce data encryption using Secure Sockets Layer (SSL) to protect data transmitted between clients and the S3 service. Failure to enforce HTTPS allows attackers to intercept sensitive data in transit, leading to data exposure and potential breaches. Untrusted IPs could access sensitive data without encryption. The impact of this misconfiguration includes unauthorized access to sensitive data, data breaches, and potential regulatory fines. Enforcing HTTPS ensures all communication with S3 buckets is encrypted, protecting data confidentiality and integrity. To mitigate this, configure bucket policies to explicitly deny all access except via HTTPS ('aws:SecureTransport: true'). Implement robust network security controls to limit access to S3 buckets only from trusted IP addresses. Regularly review and update bucket policies to reflect evolving security needs.

## Remediation

Sign into the AWS console Navigate to Amazon S3 Dashboard Click on 'Buckets' (Left Panel) Choose the reported S3 bucket On 'Permissions' tab, Click on 'Bucket Policy' Add a bucket policy that explicitly denies (Effect: Deny) all access (Action: s3:) from anybody who browses (Principal: ) to Amazon S3 objects within an Amazon S3 bucket if they are not accessed through HTTPS (aws:SecureTransport: false). Below is the sample policy: { "Sid": "ForceSSLOnlyAccess", "Effect": "Deny", "Principal": "*", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::bucket_name/*", "Condition": { "Bool": { "aws:SecureTransport": "false" } } }
