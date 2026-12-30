# OCI IAM password policy for local (non-federated) users does not have a number misconfiguration dete

ID: appsec/appsec_oci_12
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies Oracle Cloud Infrastructure(OCI) accounts that do not have a lowercase character in the password policy for local (non-federated) users. As a security best practice, configure a strong password policy for secure access to the OCI console.

## Response

Resource: oci_identity_authentication_policy Arguments: password_policy.is_numeric_characters_required resource "oci_identity_authentication_policy" "pass" { ... password_policy { ... is_numeric_characters_required = true ... } }
