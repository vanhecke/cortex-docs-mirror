# AWS SageMaker notebook instance configured with direct internet access feature misconfiguration dete

ID: appsec/appsec_aws_122
Severity: Low
Tags: cortex-cloud, appsec

We recommend that Direct Internet Access is enabled for an Amazon SageMaker Notebook Instances.

## Response

Resource: aws_sagemaker_notebook_instance Arguments: direct_internet_access resource "aws_sagemaker_notebook_instance" "test" { name = "my-notebook-instance" role_arn = aws_iam_role.role.arn instance_type = "ml.t2.medium" + direct_internet_access = "Disabled" tags = { Name = "foo" } }
