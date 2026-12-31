# AWS CloudFront web distribution using insecure TLS version misconfiguration detected in code
RuleID: APPSEC_AWS_174
Sev: LOW
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 3eb5afe3-259d-48d0-8437-ec58668be0d3
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-174

## Impact

This rule identifies AWS CloudFront web distributions which are configured with TLS versions for HTTPS communication between viewers and CloudFront. As a best practice, use recommended TLSv1.2_2021 as the minimum protocol version in your CloudFront distribution security policies.

## How to Fix

To fix this issue, ensure that the MinimumProtocolVersion property in the ViewerCertificate configuration of the AWS::CloudFront::Distribution resource is set to one of the approved TLS v1.2 versions (TLSv1.2_2018, TLSv1.2_2019, or TLSv1.2_2021). Example: Resources: MyCloudFrontDistribution: Type: AWS::CloudFront::Distribution Properties: DistributionConfig: ViewerCertificate: MinimumProtocolVersion: TLSv1.2_2021 ... ...
