# AWS EC2 instances with public IP and associated with security groups have Internet access misconfigu
RuleID: APPSEC_AWS_88
Sev: HIGH
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Ansible, CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-88

## Impact

A public IP address is an IPv4 address that is reachable from the Internet. You can use public addresses for communication between your instances and the Internet. Each instance that receives a public IP address is also given an external DNS hostname. We recommend you control whether your instance receives a public IP address as required.

## How to Fix

In this example, assign_public_ip is changed from true to false, removing the public IP address and DNS resolution. - name: Launch an EC2 instance without a public IP amazon.aws.ec2_instance: name: my_secure_ec2 image_id: ami-123456 instance_type: t2.micro network: - assign_public_ip: true + assign_public_ip: false
