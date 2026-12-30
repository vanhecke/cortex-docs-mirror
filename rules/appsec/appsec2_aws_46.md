# AWS Cloudfront Distribution with S3 have Origin Access set to disabled misconfiguration detected in

ID: appsec/appsec2_aws_46
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies the AWS CloudFront distributions which are utilizing S3 bucket and have Origin Access Disabled. The origin access identity feature should be enabled for all your AWS CloudFront CDN distributions in order to restrict any direct access to your objects through Amazon S3 URLs.
