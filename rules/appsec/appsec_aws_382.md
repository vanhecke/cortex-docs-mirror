# AWS Security Group allows unrestricted egress traffic misconfiguration detected in code
RuleID: APPSEC_AWS_382
Sev: LOW
Cat: IAM
Subcat: Overly Permissive
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-aws-382

## Impact

This rule detects whether AWS Security Groups allow unrestricted egress (outbound) traffic. Permitting unrestricted outbound traffic from your resources can increase the risk of data exfiltration and other security vulnerabilities. As a best practice, explicitly define egress rules in your Security Groups to limit outbound traffic to known and trusted destinations only.

## How to Fix

Resource: aws_security_group Arguments: egress To mitigate this issue, for Security Groups, explicitly define restricted outbound traffic rules within the egress block of your Terraform configuration. Example: resource "aws_security_group" "example" { ... - egress { - from_port = 0 - to_port = 0 - protocol = "-1" - cidr_blocks = ["0.0.0.0/0"] - } + egress { + from_port = 443 + to_port = 443 + protocol = "tcp" + cidr_blocks = ["10.0.0.0/16"] # Restrict to known, trusted destination + } }
