# Deletion protection disabled for load balancer misconfiguration detected in code

ID: appsec/appsec_aws_113
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies Elastic Load Balancers v2 (ELBv2) which are configured with deletion protection feature disabled. Enabling delete protection for these ELBs prevents irreversible data loss resulting from accidental or malicious operations. For more details refer: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#deletion-protection

## Response

Resource: aws_lb Arguments: enable_deletion_protection resource "aws_lb" "test_success" { ... + enable_deletion_protection = true }
