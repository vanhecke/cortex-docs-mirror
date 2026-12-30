# AWS EKS cluster endpoint access publicly enabled misconfiguration detected in code

ID: appsec/appsec_aws_39
Severity: Low
Tags: cortex-cloud, appsec

Amazon EKS creates an endpoint for any managed Kubernetes API server to communicate with the cluster. This API server endpoint is public to the internet by default. Access to it should be regulated using AWS IAM and native Kubernetes RBAC. We recommended that your Kubernetes API server remains private so that all communication between worker nodes and APIs stays within your VPC. If public access is needed, restrict the IP addresses that can access your API server from the internet to reduce the potential attack surface.

## Response

resource "aws_eks_cluster" "disabled" { name = "example" role_arn = "aws_iam_role.arn" vpc_config { subnet_ids = ["subnet-12345"] endpoint_public_access = False } }
