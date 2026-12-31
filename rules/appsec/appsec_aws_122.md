# AWS SageMaker notebook instance configured with direct internet access feature misconfiguration dete
RuleID: APPSEC_AWS_122
Sev: LOW
Cat: Public Exposure
Subcat: Ingress Controls
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: f7743e85-4180-44d9-b383-d45821eb0d90
Tags: cortex-cloud; appsec
src: iac-security/ai-and-machine-learning/appsec-aws-122

## Impact

We recommend that Direct Internet Access is enabled for an Amazon SageMaker Notebook Instances.

## How to Fix

Resource: aws_sagemaker_notebook_instance Arguments: direct_internet_access resource "aws_sagemaker_notebook_instance" "test" { name = "my-notebook-instance" role_arn = aws_iam_role.role.arn instance_type = "ml.t2.medium" + direct_internet_access = "Disabled" tags = { Name = "foo" } }
