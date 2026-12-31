# AWS Elasticsearch domain is not configured with HTTPS misconfiguration detected in code
RuleID: APPSEC_AWS_83
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 10a1868c-c97b-4fd1-8dd3-dc2ac172f2f1
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-83

## Impact

This rule identifies Elasticsearch domains that are not configured with HTTPS. Amazon Elasticsearch domains allow all traffic to be submitted over HTTPS, ensuring all communications between application and domain are encrypted. It is recommended to enable HTTPS so that all communication between the application and all data access goes across an encrypted communication channel to eliminate man-in-the-middle attacks.

## How to Fix

Resource: AWS::Elasticsearch::Domain Argument: Properties.DomainEndpointOptions.EnforceHTTPS Resources: Resource0: Type: 'AWS::Elasticsearch::Domain' Properties: ... DomainEndpointOptions: + EnforceHTTPS: True
