# AWS Redshift cluster instance with public access setting enabled misconfiguration detected in code
RuleID: APPSEC_AWS_87
Sev: MEDIUM
Cat: Public Exposure
Subcat: Database Endpoints
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
MappedRule: 363c26e8-3875-4b4c-a8e2-809f7fc8457f
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-87

## Impact

Redshift clusters deployed within a VPC can be accessed from: the Internet, EC2 Instances outside the VPC via VPN, bastion hosts that you can launch in your public subnet, and using Amazon Redshift's Publicly Accessible option. To use public connectivity, create your Redshift clusters with the Publicly Accessible option set to Yes, your Redshift clusters within a VPC will be fully accessible outside your VPC. If you do not want your Redshift clusters accessible from the Internet or outside your VPC, disable the Redshift Publicly Accessible option. If your AWS account allows you to create EC2-Classic clusters, the default option for Publicly Accessible is No. Public access to a Redshift cluster can increase the opportunity for malicious activity such as SQL injections or Distributed Denial of Service (DDoS) attacks.

## How to Fix

Resource: AWS::Redshift::Cluster Arguments: Properties.PubliclyAccessible Type: "AWS::Redshift::Cluster" Properties: ... - PubliclyAccessible: true + PubliclyAccessible: false
