# OCI IAM password policy for local (non-federated) users does not have minimum 14 characters misconfi
RuleID: APPSEC_OCI_18
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-oci-18

## Impact

This rule identifies Oracle Cloud Infrastructure(OCI) accounts that do not have a minimum of 14 characters in the password policy for local (non-federated) users. As a security best practice, configure a strong password policy for secure access to the OCI console.

## How to Fix

Resource: oci_identity_authentication_policy Arguments: password_policy.minimum_password_length resource "oci_identity_authentication_policy" "pass" { compartment_id = var.tenancy_id password_policy { ... minimum_password_length = 14 } }
