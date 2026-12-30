# AWS Access key enabled on root account misconfiguration detected in code

ID: appsec/appsec_aws_348
Severity: High
Tags: cortex-cloud, appsec

The rule checks that the IAM root user does not have Access Keys. The root user has the highest level of access to all the AWS resources and services. If Access Keys are attached to a root user, they can be used to make programmatic calls to AWS APIs. An unauthorized personnel can misuse this to gain full access to all AWS services and resources, potentially causing severe security breach. Hence, it is essential to ensure that IAM root user doesn't have Access keys to avoid any potential risks or compromises to the system's security.

## Response

Resource: aws_iam_access_key Arguments: user To fix this issue, you should remove any access keys associated with the IAM root user account. This can typically be done through the AWS Management Console. This approach is highly recommended as AWS root account is highly privileged and it's not recommended to use routinely. resource "aws_iam_access_key" "fail" { - user = "root" + user = "someName" }
