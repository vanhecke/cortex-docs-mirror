# EKS clusters are not running on a supported Kubernetes version misconfiguration detected in code

ID: appsec/appsec_aws_339
Severity: High
Tags: cortex-cloud, appsec

This rule is verifying whether your EKS (Elastic Kubernetes Service) clusters are running on a supported version of Kubernetes. Running your clusters on an unsupported version can lead to potential security risks and compatibility issues. Unsupported versions might not have crucial security patches and updates, making them vulnerable to attacks. Furthermore, the latest features and improvements won't be available, potentially affecting performance and functionality. Thus, this rule helps maintain your systems' security and efficiency.

## Response

Resource: aws_eks_cluster Arguments: version To fix this issue, you need to set the Kubernetes version for the EKS cluster in your Terraform configuration to a version that is currently supported by AWS. For example: The above code specifies the Kubernetes version for the EKS cluster as 1.27, which is currently supported. Setting this explicitly ensures that the cluster will not accidentally be created with a version that is not supported by AWS. The "vpc_config" block specifies the networking configuration for the EKS cluster and is required for its creation. The "role_arn" attribute specifies the IAM role that EKS uses to perform actions on AWS. resource "aws_eks_cluster" "my_cluster" { name = "my-cluster" role_arn = aws_iam_role.example.arn vpc_config { subnet_ids = ["${aws_subnet.example.id}"] } version = "1.27" }
