# AWS Security Group allows all traffic on all ports misconfiguration detected in code

ID: appsec/appsec_aws_277
Severity: Medium
Tags: cortex-cloud, appsec

By allowing all ingress traffic on all ports, AWS security group permits unrestricted internet access. Make sure that ports are defined properly

## Response

resource "aws_security_group" "example" { name = "allow-all-ingress" ingress { cidr_blocks = ["0.0.0.0/0"] - from_port = -1 - to_port = -1 + from_port = 443 + to_port = 443 protocol = "tcp" } }
