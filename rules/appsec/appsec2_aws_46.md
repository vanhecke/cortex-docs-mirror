# AWS Cloudfront Distribution with S3 have Origin Access set to disabled misconfiguration detected in
RuleID: APPSEC2_AWS_46
Sev: LOW
Cat: IAM
Subcat: Overly Permissive
FW: Terraform
Prov: AWS
MappedRule: a1340b61-fd2e-4f5b-a3b6-a867040ecf58
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec2-aws-46

## Impact

This rule identifies the AWS CloudFront distributions which are utilizing S3 bucket and have Origin Access Disabled. The origin access identity feature should be enabled for all your AWS CloudFront CDN distributions in order to restrict any direct access to your objects through Amazon S3 URLs.
