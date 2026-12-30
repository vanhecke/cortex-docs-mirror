# AWS Transfer Server is publicly exposed misconfiguration detected in code

ID: appsec/appsec_aws_164
Severity: Medium
Tags: cortex-cloud, appsec

By ensuring that your Azure Transfer Server is not public, you can help protect your data from unauthorized access or tampering. Public Azure Transfer Servers are accessible over the internet, which can make them vulnerable to external threats such as hackers or malware. By making it private, you can help ensure that only authorized users can access the data.

## Response

Resource: AWS::Transfer::Server Arguments: Properties.EndpointType Resources: VPC: Type: AWS::Transfer::Server Properties: ... + EndpointType: "VPC" # or "VPC_ENDPOINT"
