# AWS Codecommit branch changes has less than 2 approvals misconfiguration detected in code

ID: appsec/appsec_aws_257
Severity: Low
Tags: cortex-cloud, appsec

The best practice for merging new code into a code base is to have at least two reviewers. AWS CodeCommit can enforce this policy.

## Response

resource "aws_codecommit_approval_rule_template" "example" { ... content = <<EOF { "Version": "2018-11-08", "DestinationReferences": ["refs/heads/master"], "Statements": [{ "Type": "Approvers", + "NumberOfApprovalsNeeded": 2, "ApprovalPoolMembers": ["arn:aws:sts::123456789012:assumed-role/CodeCommitReview/*"] }] } EOF ... }
