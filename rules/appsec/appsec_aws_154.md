# Redshift is deployed outside of a VPC misconfiguration detected in code
RuleID: APPSEC_AWS_154
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-154

## Impact

A VPC is a virtual network in the AWS cloud that is isolated from other virtual networks. When you deploy Redshift in a VPC, you can control the inbound and outbound network traffic to and from your Redshift cluster using security groups and network access control lists (NACLs). This can help to improve the security of your Redshift cluster and protect it from unauthorized access or attacks.

## How to Fix

Resource: AWS::Redshift::Cluster Arguments: Properties.ClusterSubnetGroupName Type: "AWS::Redshift::Cluster" Properties: ... + ClusterSubnetGroupName: "subnet-ebd9cead"
