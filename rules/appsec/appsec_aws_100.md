# AWS EKS node group have implicit SSH access from 0.0.0.0/0 misconfiguration detected in code
RuleID: APPSEC_AWS_100
Sev: HIGH
Cat: Kubernetes
Subcat: Access Control
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-aws-100

## Impact

It is generally a good security practice to ensure that your AWS EKS node group does not have implicit SSH access from 0.0.0.0/0, as this means that it is not accessible over the internet via SSH. This can help to protect your EKS node group from unauthorized access, as external parties will not be able to connect to it over the internet.

## How to Fix

Resources: Nodegroup Type: 'AWS::EKS::Nodegroup' Properties: ... RemoteAccess: Ec2SshKey: <ssh key> + SourceSecurityGroups: + - ... Nodegroup2: Type: 'AWS::EKS::Nodegroup' Properties: ... - RemoteAccess: - ...
