# Data exposure risk due to AWS S3 hosting static website contains sensitive information
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: S3_BUCKET
Clouds: AWS
FID: 60001239
FType: Data exposure risk due to AWS S3 hosting static website contains sensitive information
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/data-exposure-risk-due-to-aws-s3-hosting-static-website-contains-sensitive-information

## Description

Improperly configured AWS S3 buckets hosting static websites risk exposing sensitive data. Publicly accessible S3 buckets containing sensitive information present a significant vulnerability. Attackers could exploit misconfigured access controls to download sensitive data directly from the S3 bucket. This exposes the organization to data breaches, regulatory penalties, and reputational damage. The risk increases when the bucket hosts a static website, making data easily accessible. Mitigate this risk by implementing strong access controls on the S3 bucket. Restrict access to only authorized users and applications using AWS IAM roles and policies with least privilege access. Regularly review and update these permissions. Consider using encryption at rest and in transit to further protect data. Immediately review the S3 bucket's access controls. Ensure only authorized users have access. Implement encryption and enforce the principle of least privilege. Regularly audit configurations to maintain security.

## Remediation

[MISCONFIGURATION] Login to AWS Console Goto S3 under Services Choose the reported bucket Goto Properties tab Click on Static website hosting Click on Disable website hosting Click on Save [DATA_EXPOSURE] Make sure the resource is not exposed to public. Delete or move the sensitive data if it is mistakenly place
