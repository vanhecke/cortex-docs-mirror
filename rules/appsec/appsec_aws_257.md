# AWS Codecommit branch changes has less than 2 approvals misconfiguration detected in code
RuleID: APPSEC_AWS_257
Sev: LOW
Cat: IAM
Subcat: Overly Permissive
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-257

## Impact

The best practice for merging new code into a code base is to have at least two reviewers. AWS CodeCommit can enforce this policy.

## How to Fix

resource "aws_codecommit_approval_rule_template" "example" { ... content = <<EOF { "Version": "2018-11-08", "DestinationReferences": ["refs/heads/master"], "Statements": [{ "Type": "Approvers", + "NumberOfApprovalsNeeded": 2, "ApprovalPoolMembers": ["arn:aws:sts::123456789012:assumed-role/CodeCommitReview/*"] }] } EOF ... }
