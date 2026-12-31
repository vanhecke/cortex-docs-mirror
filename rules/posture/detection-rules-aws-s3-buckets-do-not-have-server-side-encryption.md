# AWS S3 buckets do not have server side encryption
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60000053
FType: AWS S3 buckets do not have server side encryption
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-s3-buckets-do-not-have-server-side-encryption

## Description

AWS S3 buckets lacking server-side encryption expose sensitive data to unauthorized access in case of a breach. S3 buckets store objects; server-side encryption (SSE) protects this data at rest. Disabling SSE leaves data vulnerable to theft or modification if an attacker compromises the bucket's access controls or underlying infrastructure. Attackers could exploit this misconfiguration to exfiltrate sensitive information or disrupt operations. The impact of this misconfiguration is significant data exposure, leading to potential regulatory fines, reputational damage, and financial loss. Implementing SSE is crucial to protect data confidentiality and integrity, mitigating the risk of unauthorized access and data breaches. Enable SSE for all S3 buckets containing sensitive data. Regularly audit bucket configurations to ensure SSE remains active. Consider using SSE-S3 or SSE-KMS depending on your key management requirements. NOTE: Do NOT enable this rule if you are using 'Server-Side Encryption with Customer-Provided Encryption Keys (SSE-C).'

## Remediation

Login to the AWS Console and navigate to the 'S3' service Click on the reported S3 bucket Click on the 'Properties' tab Under the 'Default encryption' section, choose encryption option either AES-256 or AWS-KMS based on your requirement. For more information about Server-side encryption, Default encryption: https://docs.aws.amazon.com/AmazonS3/latest/dev/bucket-encryption.html Policy based encryption: https://docs.aws.amazon.com/AmazonS3/latest/dev/serv-side-encryption.html
