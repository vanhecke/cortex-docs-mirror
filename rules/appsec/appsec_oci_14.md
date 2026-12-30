# OCI IAM password policy for local (non-federated) users does not have an uppercase character misconf

ID: appsec/appsec_oci_14
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies Oracle Cloud Infrastructure(OCI) accounts that do not have an uppercase character in the password policy for local (non-federated) users. As a security best practice, configure a strong password policy for secure access to the OCI console.

## Response

Resource: oci_identity_authentication_policy Arguments: password_policy.is_uppercase_characters_required resource "oci_identity_authentication_policy" "pass" { ... password_policy { ... is_uppercase_characters_required = true ... } }
