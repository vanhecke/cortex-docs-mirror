# OCI IAM password policy for local (non-federated) users does not have a symbol misconfiguration dete
RuleID: APPSEC_OCI_13
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-oci-13

## Impact

This rule identifies Oracle Cloud Infrastructure(OCI) accounts that do not have a symbol in the password policy for local (non-federated) users. As a security best practice, configure a strong password policy for secure access to the OCI console.

## How to Fix

Resource: oci_identity_authentication_policy Arguments: password_policy.is_special_characters_required resource "oci_identity_authentication_policy" "pass" { compartment_id = var.tenancy_id password_policy { ... is_special_characters_required = true ... } }
