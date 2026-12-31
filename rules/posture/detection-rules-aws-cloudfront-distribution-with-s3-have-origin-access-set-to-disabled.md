# AWS Cloudfront Distribution with S3 have Origin Access set to disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDFRONT_DISTRIBUTION
Clouds: AWS
FID: 60000263
FType: AWS Cloudfront Distribution with S3 have Origin Access set to disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudfront-distribution-with-s3-have-origin-access-set-to-disabled

## Description

AWS CloudFront distributions using S3 buckets with origin access disabled pose a significant security risk. Disabling origin access allows unauthorized access to S3 objects via their direct URLs, bypassing CloudFront's security features. CloudFront's origin access identity feature controls access to S3 buckets used as origins. Disabling it removes this crucial layer of security, potentially exposing sensitive data stored in the S3 bucket. Attackers could discover and directly access these URLs, leading to data breaches or unauthorized modification. The impact of this misconfiguration is direct exposure of S3 objects, potentially resulting in data loss, regulatory fines, and reputational damage. Enabling origin access ensures that only CloudFront can access the S3 bucket, enforcing a controlled access mechanism and preventing unauthorized direct access. To mitigate this risk, ensure origin access identity is enabled for all CloudFront distributions that use S3 buckets as origins. Regularly audit CloudFront configurations and implement strong access control lists on S3 buckets to further enhance security.

## Remediation

Sign in to the AWS Console Go to CloudFront Choose the reported Distribution Click on Distribution Settings Click on 'Origins and Origin Groups Select the S3 bucket and click on Edit On the 'Restrict Bucket Access', Select Yes Click on 'Yes, Edit'
