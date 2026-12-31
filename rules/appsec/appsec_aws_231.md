# AWS NACL allows ingress from 0.0.0.0/0 to port 3389 misconfiguration detected in code
RuleID: APPSEC_AWS_231
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-231

## Impact

Network Access Control List (NACL) is stateless and provides filtering of ingress/egress network traffic to AWS resources. We recommend that NACLs do not allow unrestricted ingress access to port 3389. Removing unfettered connectivity to remote console services, such as RDP, reduces a server's exposure to risk.

## How to Fix

resource "aws_network_acl_rule" "example" { network_acl_id = aws_network_acl.example.id rule_number = 200 egress = false protocol = "tcp" rule_action = "allow" - cidr_block = "0.0.0.0/0" + cidr_block = "10.0.0.0/32" from_port = 3389 to_port = 3389 }
