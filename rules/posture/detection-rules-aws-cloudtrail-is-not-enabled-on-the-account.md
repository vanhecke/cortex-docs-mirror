# AWS CloudTrail is not enabled on the account

ID: posture/detection-rules-aws-cloudtrail-is-not-enabled-on-the-account
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Checks to ensure that CloudTrail is enabled on the account. AWS CloudTrail is a service that enables governance, compliance, operational & risk auditing of the AWS account. It is a compliance and security best practice to turn on CloudTrail to get a complete audit trail of activities across various services.

## Response

Login to the AWS Console and navigate to the 'CloudTrail' service. Follow the instructions below to enable CloudTrail on the account. http://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html
