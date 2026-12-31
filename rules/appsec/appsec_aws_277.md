# AWS Security Group allows all traffic on all ports misconfiguration detected in code
RuleID: APPSEC_AWS_277
Sev: MEDIUM
Cat: Public Exposure
Subcat: Ingress Controls
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-aws-277

## Impact

By allowing all ingress traffic on all ports, AWS security group permits unrestricted internet access. Make sure that ports are defined properly

## How to Fix

resource "aws_security_group" "example" { name = "allow-all-ingress" ingress { cidr_blocks = ["0.0.0.0/0"] - from_port = -1 - to_port = -1 + from_port = 443 + to_port = 443 protocol = "tcp" } }
