# Deletion protection disabled for load balancer misconfiguration detected in code
RuleID: APPSEC_AWS_113
Sev: MEDIUM
Cat: Public Exposure
Subcat: Load Balancing
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-aws-113

## Impact

This rule identifies Elastic Load Balancers v2 (ELBv2) which are configured with deletion protection feature disabled. Enabling delete protection for these ELBs prevents irreversible data loss resulting from accidental or malicious operations. For more details refer: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#deletion-protection

## How to Fix

Resource: aws_lb Arguments: enable_deletion_protection resource "aws_lb" "test_success" { ... + enable_deletion_protection = true }
