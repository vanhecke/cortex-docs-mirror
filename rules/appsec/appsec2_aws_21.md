# Not all IAM users are members of at least one IAM group misconfiguration detected in code
RuleID: APPSEC2_AWS_21
Sev: LOW
Cat: IAM
Subcat: Unused
FW: Terraform, Terraform Plan
Prov: AWS
MappedRule: 24e85db6-055c-4536-8886-7defaea8160b
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec2-aws-21

## Impact

It is generally a best practice to assign all IAM users to at least one IAM group. This can help to ensure that each user has the necessary permissions to perform their tasks and responsibilities. By assigning users to groups, you can more easily manage the permissions for those users. For example, if you need to change the permissions for a group of users, you can simply update the group's policy rather than updating the policies for each individual user.

## How to Fix

Resource: aws_iam_group_membership, aws_iam_group, aws_iam_user Arguments: users *and *group of aws_iam_group_membership { "resource "aws_iam_group_membership" "ok_group" { name = "tf-testing-group-membership" users = [ aws_iam_user.user_good.name, ] group = aws_iam_group.group.name } resource "aws_iam_group" "group" { name = "test-group" } resource "aws_iam_user" "user_good" { name = "test-user" } ", }
