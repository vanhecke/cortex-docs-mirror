# Not every Security Group rule has a description misconfiguration detected in code
RuleID: APPSEC_AWS_23
Sev: LOW
Cat: Public Exposure
Subcat: Ingress Controls
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-23

## Impact

This rule ensures that each security group rule has a description to help identify the purpose of the rule. Descriptions improve the manageability and understanding of security group rules.

## How to Fix

To mitigate this issue, ensure that the Description field is added to all security group rules in AWS::EC2::SecurityGroup, AWS::EC2::SecurityGroupIngress, and AWS::EC2::SecurityGroupEgress resources. Example: { "Resources": { "MySecurityGroup": { "Type": "AWS::EC2::SecurityGroup", "Properties": { "GroupDescription": "My security group", "SecurityGroupIngress": [ { ... + "Description": "Allow HTTP traffic" } ], "SecurityGroupEgress": [ { ... + "Description": "Allow HTTPS traffic" } ] } } } } --- Resources: MySecurityGroup: Type: AWS::EC2::SecurityGroup Properties: GroupDescription: My security group SecurityGroupIngress: - IpProtocol: tcp ... + Description: Allow HTTP traffic SecurityGroupEgress: - IpProtocol: tcp ... + Description: Allow HTTPS traffic
