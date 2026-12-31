# OCI security group allows unrestricted ingress access to port 22 misconfiguration detected in code
RuleID: APPSEC_OCI_22
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: Terraform
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-oci-22

## Impact

Security groups are stateful and provide filtering of ingress/egress network traffic to OCI resources. We recommend that security groups do not allow unrestricted ingress access to port 22. Removing unfettered connectivity to remote console services, such as SSH, reduces a server's exposure to risk.

## How to Fix

resource "oci_core_network_security_group_security_rule" "pass" { ... direction = "INGRESS" protocol = "all" source = "0.0.0.0/0" tcp_options { destination_port_range { + max = 25 - min = 25 - max = 22 - min = 22 } } }
