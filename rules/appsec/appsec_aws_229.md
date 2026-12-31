# AWS NACL allows ingress from 0.0.0.0/0 to port 21 misconfiguration detected in code
RuleID: APPSEC_AWS_229
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-229

## Impact

Network Access Control List (NACL) is stateless and provides filtering of ingress/egress network traffic to AWS resources. We recommend that NACLs do not allow unrestricted ingress access to port 21. Removing unfettered connectivity to remote console services, such as FTP, reduces a server's exposure to risk.

## How to Fix

resource "aws_network_acl_rule" "example" { network_acl_id = aws_network_acl.example.id rule_number = 200 egress = false protocol = "tcp" rule_action = "allow" - cidr_block = "0.0.0.0/0" + cidr_block = "10.0.0.0/32" from_port = 21 to_port = 21 }
