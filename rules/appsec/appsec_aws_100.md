# AWS EKS node group have implicit SSH access from 0.0.0.0/0 misconfiguration detected in code

ID: appsec/appsec_aws_100
Severity: High
Tags: cortex-cloud, appsec

It is generally a good security practice to ensure that your AWS EKS node group does not have implicit SSH access from 0.0.0.0/0, as this means that it is not accessible over the internet via SSH. This can help to protect your EKS node group from unauthorized access, as external parties will not be able to connect to it over the internet.

## Response

Resources: Nodegroup Type: 'AWS::EKS::Nodegroup' Properties: ... RemoteAccess: Ec2SshKey: <ssh key> + SourceSecurityGroups: + - ... Nodegroup2: Type: 'AWS::EKS::Nodegroup' Properties: ... - RemoteAccess: - ...
