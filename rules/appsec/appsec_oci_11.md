# OCI IAM password policy for local (non-federated) users does not have a lowercase character misconfi
RuleID: APPSEC_OCI_11
Sev: MEDIUM
Cat: IAM
Subcat: Authentication Policies
FW: Terraform, Terraform Plan
Prov: ORACLE
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-oci-11

## Impact

This rule identifies Oracle Cloud Infrastructure(OCI) accounts that do not have a lowercase character in the password policy for local (non-federated) users. As a security best practice, configure a strong password policy for secure access to the OCI console.

## How to Fix

Resource: oci_identity_authentication_policy Arguments: password_policy.is_lowercase_characters_required resource "oci_identity_authentication_policy" "pass" { ... password_policy { is_lowercase_characters_required = true ... } }
