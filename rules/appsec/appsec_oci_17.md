# OCI VCN Security list has stateful security rules misconfiguration detected in code
RuleID: APPSEC_OCI_17
Sev: MEDIUM
Cat: Public Exposure
Subcat: Ingress Controls
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-oci-17

## Impact

This rule identifies the OCI Virtual Cloud Networks (VCN) security lists that have stateful ingress rules configured in their security lists. It is recommended that Virtual Cloud Networks (VCN) security lists are configured with stateless ingress rules to slow the impact of a denial-of-service (DoS) attack.

## How to Fix

Resource: oci_core_security_list Arguments: vcn_id + ingress_security_rule resource "oci_core_security_list" "pass" { compartment_id = oci_identity_compartment.tf-compartment.id vcn_id = oci_core_vcn.test_vcn.id ingress_security_rules { protocol = "all" source="192.168.1.0/24" - stateless = false } }
