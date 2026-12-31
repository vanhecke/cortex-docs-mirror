# OCI security lists allows unrestricted ingress access to port 3389 misconfiguration detected in code
RuleID: APPSEC_OCI_20
Sev: LOW
Cat: Public Exposure
Subcat: Sensitive Ports
FW: Terraform
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-oci-20

## Impact

This rule identifies Security list that allow inbound traffic on RDP port (3389) from the public internet. As a best practice, restrict security groups to only allow permitted traffic and limit brute force attacks on your network.

## How to Fix

resource "oci_core_security_list" "pass0" { ... ingress_security_rules { ... source = "0.0.0.0/0" tcp_options { max = 4000 + min = 3390 - min = 3389 ... } } }
