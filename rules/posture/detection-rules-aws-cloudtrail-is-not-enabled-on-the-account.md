# AWS CloudTrail is not enabled on the account
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CLOUDTRAIL_TRAIL
Clouds: AWS
FID: 60000033
FType: AWS CloudTrail is not enabled on the account
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cloudtrail-is-not-enabled-on-the-account

## Description

Checks to ensure that CloudTrail is enabled on the account. AWS CloudTrail is a service that enables governance, compliance, operational & risk auditing of the AWS account. It is a compliance and security best practice to turn on CloudTrail to get a complete audit trail of activities across various services.

## Remediation

Login to the AWS Console and navigate to the 'CloudTrail' service. Follow the instructions below to enable CloudTrail on the account. http://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html
