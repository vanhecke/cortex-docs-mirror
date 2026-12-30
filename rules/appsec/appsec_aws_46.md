# EC2 user data exposes secrets misconfiguration detected in code

ID: appsec/appsec_aws_46
Severity: High
Tags: cortex-cloud, appsec

User Data is a metadata field of an EC2 instance that allows custom code to run after the instance is launched. It contains code exposed to any entity which has the most basic access to EC2, even read-only configurations. This code is not encrypted. Removing secrets from easily-accessed unencrypted places reduces the risk of passwords, private keys and more from being exposed to third parties.

## Response

Resource: AWS::EC2::Instance Argument: Properties.UserData Resources: Instance: Type: AWS::EC2::Instance Properties: ... - UserData: "..."
