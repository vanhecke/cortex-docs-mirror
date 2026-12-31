# AWS Transfer Server is publicly exposed misconfiguration detected in code
RuleID: APPSEC_AWS_164
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-164

## Impact

By ensuring that your Azure Transfer Server is not public, you can help protect your data from unauthorized access or tampering. Public Azure Transfer Servers are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## How to Fix

Resource: AWS::Transfer::Server Arguments: Properties.EndpointType Resources: VPC: Type: AWS::Transfer::Server Properties: ... + EndpointType: "VPC" # or "VPC_ENDPOINT"
