# AWS EKS cluster endpoint access publicly enabled misconfiguration detected in code
RuleID: APPSEC_AWS_39
Sev: LOW
Cat: Kubernetes
Subcat: Management Services Exposure
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 4b508cb7-9a42-4ad2-a2e3-ed3921e00015
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-39

## Impact

Amazon EKS creates an endpoint for any managed Kubernetes API server to communicate with the cluster. This API server endpoint is public to the internet by default. Access to it should be regulated using AWS IAM and native Kubernetes RBAC. We recommended that your Kubernetes API server remains private so that all communication between worker nodes and APIs stays within your VPC. If public access is needed, restrict the IP addresses that can access your API server from the internet to reduce the potential attack surface.

## How to Fix

resource "aws_eks_cluster" "disabled" { name = "example" role_arn = "aws_iam_role.arn" vpc_config { subnet_ids = ["subnet-12345"] endpoint_public_access = False } }
